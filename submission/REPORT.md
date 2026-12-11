# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Võ Lê Hải Đăng · MSSV: 2A202603577 · Máy đo : Windows, AMD64, Python 3.11.4

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- SLI: `availability` (tỉ lệ request thành công 200, SLO `0.99`) và `ttft_p95_ms` (độ trễ Time-To-First-Token phân vị 95, SLO `800 ms`) trong cửa sổ 30 ngày (`submission/slo.json`).
- Lý do tách TTFT và TPOT: TTFT (Time-To-First-Token) phản ánh độ trễ khởi tạo/hàng đợi và khả năng phản hồi tức thì của hệ thống (người dùng thấy chữ đầu tiên), trong khi TPOT (Time-Per-Output-Token) phản ánh tốc độ sinh token khi stream. Tách riêng giúp phát hiện đúng nút thắt (queueing/prefill vs decode throughput).

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:
- Tự tính từ `results/baseline.requests.jsonl` (137 requests): sắp xếp `ttft_ms` tăng dần, tại chỉ số `int(0.95 * 137) = 130` cho giá trị `203.0 ms`, khớp chính xác với `ttft_ms.p95 = 203.0` trong `results/baseline.json` ban đầu (trước khi bật `TokenBucket` với `tenant_rate_per_s = 9.0`, sau `lab.py all` p95 TTFT là `172.0 ms`, `success_rate = 0.9708`).

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
- Với SLO availability `0.99` (error budget `1%`):
  - Thời gian lỗi cho phép trong 30 ngày: `30 * 24 * 60 * 0.01 = 432 phút` (7,2 giờ).
  - Tổng request trong 30 ngày ở mức 300 req/phút: `30 * 24 * 60 * 300 = 12.960.000 requests`.
  - Số request lỗi cho phép: `12.960.000 * 0.01 = 129.600 requests`.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | `0.7681` / `172.0 ms` / `x1.0` | `0.0` / `None` / `x1.0` | `0.8395` / `188.0 ms` / `x1.0` |
| Retry (`max_attempts=3`, full jitter) + CircuitBreaker (`threshold=5`, `reset_s=2.0`) + Fallback (`fallback-small`) (`results/chaos.json`) | `1.0` / `250.0 ms` / `x1.29` | `1.0` / `203.0 ms` / `x1.304` | `0.8889` / `1141.0 ms` / `x1.494` |

**B2.** Status được retry và lý do:
- Retry các mã lỗi tạm thời: `429` (Too Many Requests) và `5xx` (`500 <= status < 600`, gồm 500, 502, 503, 504). Không retry các lỗi `4xx` khác (như 400, 401, 403, 404) vì đây là lỗi từ phía client/request, retry sẽ không thành công và gây lãng phí tài nguyên.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Khi provider trả `429` kèm `retry-after`, việc tôn trọng `retry-after` (và cap tối đa `0.5 s` trong `backoff_delay`) giúp giảm áp lực lên provider và tăng `success_rate` từ `0.8395` lên `0.8889`, nhưng làm tổng thời gian chờ trước khi có token đầu tiên tăng lên (`p95 TTFT` tăng từ `188.0 ms` lên `1141.0 ms`, vượt ngưỡng SLO `800 ms` nên `good_rate = 0.8272`).

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Năng lực hệ thống khoảng `~15 req/s`. Trong kịch bản `fairness`, `shop` gửi `5 req/s` và `noisy` spam `30 req/s`; trong `baseline` và `chaos`, `shop` gửi `8 req/s`.
- Chọn `tenant_rate_per_s = 9.0` và `tenant_burst = 10` để `shop` (5–8 req/s) không bị bóp băng thông ở điều kiện bình thường, đồng thời giới hạn `noisy` xuống tối đa `9 req/s` (tổng tải vào gateway tối đa `5 + 9 = 14 req/s < 15 req/s`).

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- `should_shed` kiểm tra `inflight >= CONFIG["max_inflight"]` (`max_inflight = 12`) để trả `503` sớm thay vì xếp hàng gây tăng độ trễ dây chuyền cho mọi request.
- Kết quả `results/fairness.json` sau khi áp dụng `TokenBucket` và `should_shed`: `shop` đạt `good_rate = 0.9722` (`p95 TTFT = 297.0 ms`), `noisy` bị giới hạn còn `good_rate = 0.3148`.

**C3.** Token bucket khi có nhiều replica và bản production:
- `TokenBucket` trong bộ nhớ (`threading.Lock`) chỉ cô lập được trên 1 replica; khi scale nhiều replica ở production, mỗi replica giữ một bucket riêng nên tổng rate cho phép sẽ nhân theo số replica (`N * rate`).
- Bản production cần dùng distributed rate limiter tập trung (ví dụ Redis với Lua script / sliding window hoặc token bucket) hoặc sticky routing theo `tenant_id`.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:
- Số liệu từ `results/ramp.csv` và `results/ramp_meta.json`:
  - `4 req/s`: goodput `3.5`, p95 TTFT `171.0 ms`, good `1.0`
  - `8 req/s`: goodput `6.33`, p95 TTFT `203.0 ms`, good `1.0`
  - `12 req/s`: goodput `11.83`, p95 TTFT `390.0 ms`, good `1.0`
  - `16 req/s`: goodput `16.33`, p95 TTFT `500.0 ms`, good `0.9333` (điểm đầu gối ~15–16 req/s)
  - `20 req/s`: goodput `16.17`, p95 TTFT `500.0 ms`, good `0.8362`
  - `24 req/s`: goodput `16.17`, p95 TTFT `516.0 ms`, good `0.669`
  - `28 req/s`: goodput `16.83`, p95 TTFT `516.0 ms`, good `0.5706`
- Trước khi giới hạn `max_inflight = 12` (khi `should_shed` dùng `recent_p95_ttft_ms > 750`), goodput ở `28 req/s` sụp đổ xuống `3.0 req/s`. Sau khi đặt `max_inflight = 12`, goodput ở `28 req/s` giữ ổn định ở `16.83 req/s` (đạt >100% so với mức đỉnh `16.33` ở 16 req/s).

**D2.** Kiểm Little's law:
- Theo định luật Little: $L = \lambda \cdot W$. Với thông lượng bão hòa $\lambda \approx 15\text{--}16\text{ req/s}$ và thời gian phục vụ trung bình $W \approx 0.7\text{--}0.8\text{ s}$ (bao gồm prefill + decode), số lượng request đồng thời tối ưu là $L \approx 15 \times 0.75 \approx 11\text{--}12$. Giá trị `max_inflight = 12` khớp với tính toán này, giữ được goodput tối đa mà p95 TTFT vẫn quanh `500 ms` (< SLO `800 ms`).

**D3.** Số replica cho 60 req/s và giả định:
- Mỗi replica đạt goodput tối đa ~`16 req/s`. Để phục vụ `60 req/s` cần tối thiểu `ceil(60 / 16) = 4` replicas; nếu tính thêm biên an toàn N+1 hoặc giữ tải dưới điểm đầu gối (~80% capacity, tức ~12.8 req/s/replica) thì cần `ceil(60 / 12.8) = 5` replicas.
- Giả định: tải phân bố đều qua load balancer, không có điểm nghẽn chung ở provider/database bên ngoài, và phân bố độ dài prompt/output tương đương bài đo `ramp`.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule:
- Cấu hình trong `submission/alerts.json` (SLO `0.99`, error budget 30 ngày = `1%`), kiểm chứng qua `results/alerts.json`:
  - `fast-burn-1h` (`severity: page`, `long_window_min: 60`, `short_window_min: 5`, `burn_rate: 14.4`): tiêu thụ `2%` error budget trong 1 giờ.
  - `medium-burn-6h` (`severity: page`, `long_window_min: 360`, `short_window_min: 30`, `burn_rate: 6.0`): tiêu thụ `5%` error budget trong 6 giờ.
  - `slow-burn-24h` (`severity: ticket`, `long_window_min: 1440`, `short_window_min: 120`, `burn_rate: 1.5`): tiêu thụ `5%` error budget trong 24 giờ.
- Kết quả `results/alerts.json`: `fast_burn_paged: True`, `slow_burn_paged: True`, `chronic_ticketed: True`, `chronic_paged: False`, `blip_paged: False`, `noise_pages: 0`.

**E2.** Runbook cảnh báo page nhanh:
1. **Xác nhận tác động**: Kiểm tra dashboard SLI (`availability`, `ttft_p95_ms`) và xác định lỗi tập trung ở model nào (`main-large` hay `fallback-small`) hoặc tenant nào.
2. **Kiểm tra nguyên nhân nhanh**: Xem tỉ lệ `429` (rate limit), `503` (provider lỗi/quá tải), hoặc `inflight` chạm ngưỡng `max_inflight`.
3. **Giảm thiểu (Mitigation)**:
   - Nếu `main-large` lỗi/sập: xác nhận `CircuitBreaker` đã mở và traffic đã chuyển sang `fallback-small`.
   - Nếu do một tenant spam: kiểm tra `TokenBucket` và tạm thời giảm `tenant_rate_per_s` cho tenant gây nhiễu.
   - Nếu quá tải toàn cục: giảm `max_inflight` hoặc scale thêm replica.
4. **Leo thang (Escalate)**: Nếu sau 15 phút lỗi không giảm, leo thang lên on-call provider/infra và thông báo trạng thái cho stakeholder.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):
- **Tóm tắt**: Sự cố `fast_burn` kích hoạt cảnh báo `fast-burn-1h` (burn rate >= 14.4x), tiêu thụ nhanh error budget của dịch vụ `cskh-agent-gateway`.
- **Nguyên nhân gốc rễ**: Tỉ lệ lỗi từ upstream/provider tăng đột biến trong thời gian ngắn (hoặc quá tải không được shed sớm), khiến nhiều request thất bại liên tiếp.
- **Phát hiện & Phản ứng**: Hệ thống cảnh báo multi-window multi-burn-rate phát hiện trong vòng 5–60 phút (`fast_burn_paged: True`) và không bị nhiễu bởi các blip ngắn (`blip_paged: False`, `noise_pages: 0`).
- **Hành động khắc phục (Action Items)**:
  1. Đảm bảo `CircuitBreaker` và `fallback_model` (`fallback-small`) hoạt động để cô lập lỗi upstream.
  2. Duy trì `TokenBucket` và `should_shed` (`max_inflight = 12`) để bảo vệ SLO cho tenant ưu tiên.
  3. Theo dõi `slow-burn-24h` dạng ticket để xử lý các suy giảm âm ỉ trước khi cạn error budget.

## Ghi chú dùng AI

Sử dụng trợ lý AI để hỗ trợ tư vấn triển khai tham số `TokenBucket`/`max_inflight`, cấu hình luật burn-rate trong `submission/alerts.json`. Toàn bộ kết quả đã được kiểm chứng bằng `python lab.py all` và `python -m labkit`
