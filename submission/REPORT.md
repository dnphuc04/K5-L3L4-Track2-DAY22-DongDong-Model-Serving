# LAB 22 · Báo cáo serving Trợ lý Vận hành

Thành viên duy nhất **Đồng Ngọc Phúc** · Mã học viên **2A202603399**

Máy AMD Ryzen 7 H 255, RAM 32 GB, Windows 11, Radeon 780M tích hợp

Engine llama.cpp b12977 bản CPU x64 · Model Qwen3-0.6B · Ngày đo 2026-12-08

## Khuyến nghị

Dùng llama.cpp b12977 với Qwen3-0.6B-Q8_0.gguf và 2 slot ở tải 0.357 req/s. Model qua gate, 19/20 request đạt cả hai ngưỡng, TTFT p95 là 1.836 s, ITL p50 là 44.7 ms và goodput đạt 0.331 req/s.

Với 4 slot, goodput ở tải 0.713 req/s cao hơn (0.420 req/s), nhưng chỉ 13/20 request đạt đồng thời hai ngưỡng. TTFT p95 là 1.212 s và ITL p50 là 90.9 ms.

| Thông số | Giá trị |
|---|---|
| Bản quant khuyến nghị | Qwen3-0.6B-Q8_0.gguf |
| Số slot | 2 |
| Knee của cấu hình đề xuất (req/s) | 0.357 |
| SLO ghi trước khi đo | TTFT p95 ≤ 2 s, ITL ≤ 100 ms |

## 1 · KV calculator

Với attention chuẩn, mỗi token cần hai vector K và V ở mỗi KV head và mỗi lớp. Số byte mỗi token bằng `2 × số lớp × số KV head × head_dim × byte mỗi phần tử`. Nhân với 4096 token và chia cho 2²⁰ để đổi sang MiB.

| Config | Byte/token f16 | KV f16 ở 4096 token (MiB) |
|---|---:|---:|
| Qwen3-0.6B.json | 114688 | 448.0 |
| Qwen3-1.7B.json | 114688 | 448.0 |
| Qwen3-14B.json | 163840 | 640.0 |
| Qwen3-4B.json | 147456 | 576.0 |
| Qwen3-8B.json | 147456 | 576.0 |

Đối chiếu log server ở cùng context 4096.

| Kiểu KV | Tính (MiB) | Server (MiB) | Sai lệch (%) |
|---|---:|---:|---:|
| f16 | 448.00 | 448.00 | 0.00 |
| q8_0 | 238.00 | 238.00 | 0.00 |

## 2 · Thứ tự prompt

Dự đoán trước khi đo: A tái sử dụng phần cố định sau lượt đầu nên có TTFT trung vị thấp hơn B. Giờ thay đổi ở đầu làm ngắn tiền tố chung của B, kể cả với `--cache-reuse 256`.

| Biến thể | Lượt | TTFT trung vị (ms) | prompt_n trung vị | cache_n trung vị |
|---|---:|---:|---:|---:|
| A·reuse 0 | 20 | 361 | 42 | 2990 |
| B·reuse 0 | 20 | 5076 | 3018 | 14 |
| B·reuse 256 | 20 | 4996 | 3018 | 14 |

A nhanh hơn B reuse 0 khoảng 14.1 lần theo TTFT trung vị. A tái sử dụng 2990 token so với 14 token ở B. Với reuse 256, B tái sử dụng 14 token.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Gate ghi trước khi đo gồm mean KLD ≤ 0,05, trùng token xác suất cao nhất ≥ 90% và giảm ≤ 5 điểm phần trăm trên 30 câu tiếng Việt so với Q8_0. Ngưỡng cuối tương ứng với tối đa một câu đúng bị mất. Logits tham chiếu được tính từ Qwen3-0.6B BF16.

| Model | GiB | pp512 (token/s) | tg128 (token/s) | Mean KLD | Trùng top (%) | Đúng | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3-0.6B-Q4_K_M.gguf | 0.37 | 1125.1 ± 53.9 | 108.8 ± 0.6 | 0.0603 | 85.7 | 17/30 | Trượt |
| Qwen3-0.6B-Q8_0.gguf | 0.60 | 529.9 ± 68.9 | 70.1 ± 1.5 | 0.0014 | 97.5 | 22/30 | Qua |

So với Q8_0, Q4_K_M thay đổi tốc độ prefill +112.3% và tốc độ decode +55.3% trên máy này, qua 3 lần lặp mỗi phép đo. Ở cấu hình này prefill cũng thay đổi rõ trong benchmark pp512. Tốc độ bench phụ thuộc kernel CPU và điều kiện đo; số này không thay cho TTFT của prompt dài có cache.

![Quant ladder](../results/quant.svg)

## 4 · Knee

SLO đặt trước khi đo gồm TTFT p95 ≤ 2 giây và ITL ≤ 100 ms. Dự đoán 2 slot chịu tải tốt hơn 1 slot, còn 4 slot có thể làm tăng ITL do các request chia sẻ tài nguyên.

Sweep chạy trên Qwen3-0.6B-Q8_0.gguf với `--np 1 2 4 --stop-factor 999`. Tải Poisson open-loop với seed 22, warm-up từng slot, prefix dùng chung, 4096 token context mỗi slot và 32 token đầu ra mỗi request. Starter xét TTFT, lỗi và độ ổn định hàng chờ khi tính knee. Goodput tính trên các request đạt cả TTFT và ITL. Khuyến nghị ưu tiên cấu hình có tỷ lệ request đạt cả hai ngưỡng cao hơn.

| Slot | Tải (req/s) | TTFT p95 (s) | ITL p50 (ms) | Goodput (req/s) | Ổn định |
|---:|---:|---:|---:|---:|---|
| 1 | 0.357 | 2.492 | 33.9 | 0.296 | Có |
| 1 | 0.535 | 3.155 | 34.3 | 0.358 | Có |
| 1 | 0.713 | 4.413 | 33.9 | 0.122 | Có |
| 1 | 0.892 | 6.762 | 34.3 | 0.130 | Có |
| 1 | 1.070 | 9.313 | 34.5 | 0.134 | Không |
| 1 | 1.427 | 13.041 | 34.4 | 0.103 | Không |
| 2 | 0.357 | 1.836 | 44.7 | 0.331 | Có |
| 2 | 0.535 | 2.187 | 52.3 | 0.440 | Có |
| 2 | 0.713 | 2.442 | 52.7 | 0.542 | Có |
| 2 | 0.892 | 2.941 | 57.2 | 0.646 | Có |
| 2 | 1.070 | 3.670 | 54.8 | 0.299 | Có |
| 2 | 1.427 | 5.865 | 51.5 | 0.281 | Không |
| 2 | 1.783 | 7.322 | 51.4 | 0.246 | Không |
| 4 | 0.357 | 0.953 | 60.8 | 0.278 | Có |
| 4 | 0.535 | 0.818 | 75.2 | 0.385 | Có |
| 4 | 0.713 | 1.212 | 90.9 | 0.420 | Có |
| 4 | 0.892 | 1.056 | 103.2 | 0.304 | Có |
| 4 | 1.070 | 3.067 | 100.8 | 0.268 | Có |
| 4 | 1.427 | 3.814 | 104.1 | 0.148 | Có |
| 4 | 1.783 | 5.196 | 98.4 | 0.158 | Không |
| 4 | 2.140 | 5.490 | 90.8 | 0.342 | Không |

Knee theo TTFT là 0.357 req/s với 2 slot và 0.892 req/s với 4 slot. Một slot đã vượt ngưỡng 2 giây ở mức tải thấp nhất được thử. Ở cùng tải 0.357 req/s, thêm slot từ 1 lên 2 rồi 4 giảm TTFT p95 từ 2.49 xuống 1.84 rồi 0.95 giây, đồng thời tăng ITL p50 từ khoảng 34 lên 45 rồi 61 ms. Tại knee 0.892 req/s của 4 slot, ITL p50 đạt 103.2 ms, vượt ngưỡng ITL.

![Knee](../results/sweep.svg)

## Giới hạn

Kết quả đo bằng model 0.6B trên CPU, nên cần đo lại nếu triển khai Qwen3-8B, dùng GPU hoặc đổi máy. Điểm tiếng Việt chỉ dựa trên 30 câu synthetic và chưa đo bài needle context dài. Máy chỉ đo một engine và sweep trên bản quant đã qua gate. Tải dùng prefix chung đã warm-up nên cache lạnh hoặc prefix khác nhau có thể làm TTFT tăng. Mỗi rate dùng 20 request cùng một seed, vì vậy p95 nhạy với các lượt chậm và mức tải giữa hai điểm thử chưa được kiểm chứng.
