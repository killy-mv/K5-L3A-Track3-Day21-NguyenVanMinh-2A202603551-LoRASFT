# LAB 21 · Báo cáo

**Nhóm:** Nguyễn Văn Minh (cá nhân) · **Lớp:** L3A · **Máy:** NVIDIA GeForce RTX 3050 Ti Laptop GPU (4 GB VRAM, CUDA)
**Đường:** LogiX · **Model:** `Qwen/Qwen3-0.6B` · **Adapter:** tự train, nhãn `live`
**Repo:** https://github.com/killy-mv/K5-L3A-Track3-Day21-NguyenVanMinh-2A202603551-LoRASFT
**Adapter / GGUF:** [Hugging Face repository](https://huggingface.co/killyyyyyy/lab21-qwen3-0.6b-logix-lora) — adapter tại `adapter/`; GGUF F16 tại `gguf/n21-f16.gguf`, Q8_0 tại `gguf/n21-Q8_0.gguf`, Q4_K_M tại `gguf/n21-Q4_K_M.gguf`.
**Công cụ AI đã dùng:** ChatGPT (hỗ trợ xử lý lỗi kỹ thuật và rà soát kết quả/tài liệu).

## 1 · Mask audit

Ở sample A-0002, chế độ decision tính loss trên 37/1,194 token (3.1%), chỉ gồm tool call cuối cùng và token kết thúc. Tool result không mang loss; nếu học cả observation, model có thể học cách bắt chước hoặc tự tạo kết quả môi trường thay vì học quyết định gọi tool. Chế độ all-assistant tính 106 token, còn everything tính cả 1,194 token. Prefix của quyết định cuối khớp prompt inference; khi xét toàn trajectory chỉ 1/4 lượt khớp, vì vậy dữ liệu train được tách thành một row cho mỗi quyết định.

## 2 · Train

**Config:** LoRA r=16, α=32, target all-linear, lr=2e-4, 1 epoch, effective batch=8, max_length=1536 tokens, seed=21; 130 steps. **Data:** pool 1,058 → 782 sau verdict filter → 727 sau dedupe; tạo 1,040 training rows, 1,118,648 tokens, 34,400 supervised tokens (3.08%). **Thời gian:** 5,277.3 giây (88.0 phút), CUDA/BF16. Loss ghi nhận giảm từ 0.6821 (step 5) xuống 0.0045 (step 130); loss phản ánh mức khớp dữ liệu train, không thay thế benchmark hành vi.

## 3 · Base vs adapted trên cùng dev task IDs (20 tasks, k=3)

| Run | Prompt | Pass@1 | Pass^k | Tokens / task giải được |
|---|---:|---:|---:|---:|
| Base (prompt tốt nhất) | few | 0.38 | 0.35 | 10,432 |
| Adapted | zero | 0.98 | 0.95 | 3,060 |

**Regression check · contract SQL (không train):** pass^k tăng từ 0.10 (base few) lên 0.25 (adapted few). **Kết luận:** trên cùng 20 dev tasks, adapter tăng pass^k của tool contract thêm 0.60 so với prompt few-shot tốt nhất; tokens/task giải được giảm khoảng 70.7%. Kết quả SQL trên slice này không cho thấy suy giảm, nhưng chưa đủ để kết luận khả năng tổng quát.

## 4 · Export

| Bản chạy | Kích thước | Pass@1 | Pass^k | Format |
|---|---:|---:|---:|---:|
| Adapted HF (trước export) | — | 0.9833 | 0.95 | 1.00 |
| GGUF F16 | 1,198.2 MB | 1.00 | 1.00 | 1.00 |
| GGUF Q8_0 | 639.4 MB | 1.00 | 1.00 | 1.00 |
| GGUF Q4_K_M | 396.7 MB | 1.00 | 1.00 | 1.00 |

Ba bản GGUF được benchmark lại trên cùng 20 task IDs với k=3; cả ba đạt pass^k=1.00, không giảm so với HF trên slice này. Chat template được lưu trong GGUF và template kwargs được truyền khi chạy; đối chiếu cho thấy task IDs trùng nhau.

## 5 · Giới hạn phép đo

Benchmark chỉ gồm 20 dev tasks, mỗi task chạy 3 lượt, một seed và một cấu hình train; dữ liệu LogiX là synthetic. Kết quả có thể thay đổi trên task mới, seed khác hoặc phần cứng/runtime khác; vì vậy số liệu chỉ phản ánh slice đã đo, chưa đại diện cho toàn bộ phân phối task.
