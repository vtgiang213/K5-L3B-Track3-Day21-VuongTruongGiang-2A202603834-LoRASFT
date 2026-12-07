# LAB 21 · Báo cáo (1 trang)

Thành viên: Vương Trường Giang (2A202603834, L3B) · Máy: Colab Tesla T4 (FP16) · Adapter: live
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-VuongTruongGiang-2A202603834-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Lab 21 - Model](https://drive.google.com/drive/folders/1uqqzAKVVYKEy0RjXjCb8zhQMPDxRRrDn?usp=sharing) · Công cụ AI đã dùng: Codex

## 1 · Mask audit
Ở mẫu `A-0002`, model đọc danh sách xe rảnh từ `find_vehicles` rồi chọn `XL-89`. Trong 1194 token của dòng này, loss chỉ tính trên 37 token của lời gọi `assign_vehicle` và dấu kết thúc `<|im_end|>`.

## 2 · Train
LoRA dùng `r=16`, `α=32`, `all-linear`, `lr=2e-4` và 1 epoch. Sau khi lọc theo verdict và bỏ mẫu trùng, còn 1040 dòng quyết định tool-call. Tập train và dev tách theo `task_id`. Lượt train đủ 130 bước mất 11.4 phút.

Loss train giảm từ 0.6457 ở bước 5 xuống 0.0041 ở bước 130. Muốn biết model có gọi đúng tool để giải task hay không thì xem kết quả chấm trên dev ở mục 3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.92 | 3505 |
| regression SQL | few, base → adapted | 0.17 → 0.20 | |

Adapter giải đúng cả ba lượt ở 55/60 task tool-call, còn base few-shot đạt 15/60. Mỗi lượt giải thành công tốn khoảng một phần tư số token của base. Cả 5 lượt chấm chạy `live` trên Colab T4 với batch 8.

## 4 · Export trên cùng 30 task tool-call dev (k = 3)

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 96.67% |
| `n21-f16.gguf` | 1198.2 | 96.67% |
| `n21-Q8_0.gguf` | 639.4 | 96.67% |
| `n21-Q4_K_M.gguf` | 396.7 | 80.00% |

Q8_0 gần bằng nửa dung lượng F16 và giữ cùng điểm pass³. Q4_K_M xuống 80.00%. `llama-server` dùng chat template trong file GGUF khi chạy lại trên cùng tập task.

## 5 · Điều chúng tôi chưa chắc
Adapter được train một lần với seed `21` (`results/train_meta.json`). CP3 đo 60 task mỗi contract, mỗi task thử 3 lần. Điểm SQL tăng 3.33 điểm phần trăm trong lần đo này. CP4 chỉ chấm lại 30 task tool-call đầu tiên, nên kết quả GGUF áp dụng cho lát cắt đó.
