
# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Tài Minh Huy (cá nhân) · Máy: NVIDIA GeForce RTX 3080 Laptop GPU 16 GB, Windows · Adapter: live do cá nhân train

Đường: LogiX · Model: Qwen/Qwen3-0.6B

Repo: K5-L3B-Track3-Day21-NguyenTaiMinhHuy-2A202603828-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`

Link adapter / GGUF: [Link Google Drive](https://drive.google.com/drive/folders/1yGkoqC2CieYUNh55gBC-efM0SoX7uuzE)

Công cụ AI đã dùng: ChatGPT - hỗ trợ thiết lập môi trường, xử lý lỗi tương thích Windows, giải thích kết quả và trình bày báo cáo.

## 1 · Mask audit

Ở mode decision, chỉ quyết định hiện tại của assistant được tính loss, ví dụ 37/1194 token (3.1%) trong mẫu A-0002. System prompt, user prompt, các quyết định trước đó và tool results chỉ được sử dụng làm context. Cách này giúp model học cách đưa ra quyết định gọi tool thay vì học cách tạo lại dữ liệu do tool trả về.

## 2 · Train

Config: r=16, α=32, target modules=all-linear, lr=2e-4, epochs=1, dropout=0.05, effective batch=8, max length=1536, seed=21, precision=bf16.

Rows: 1040 · Steps: 130 · Thời gian: 40.22 phút.

Training loss giảm từ 0.6825 tại step 5 xuống 0.0049 tại step 130, cho thấy model học được các decision trong tập train. Tuy nhiên, loss thấp không chứng minh model hoạt động tốt trên dữ liệu mới, nên cần đánh giá trên tập dev riêng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10060 |
| adapted | zero | 1.00 | 3053 |
| regression: SQL contract | base → adapted | 0.20 → 0.35 | |

Kết luận: LoRA SFT đạt kết quả tốt hơn baseline few-shot trên tool contract, với pass^k tăng 65 điểm phần trăm và tokens/solved giảm 69.65%. Đổi lại, cần thêm thời gian training và lưu adapter. Không phát hiện suy giảm trên tập SQL dev đã đánh giá; pass^k tăng từ 0.20 lên 0.35. Tất cả các run đều sử dụng kết quả live.

## 4 · Export

| file | MB | pass^k |
|---|---:|---:|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.95 |

F16 và Q8_0 giữ nguyên pass^k sau export. Q4_K_M giảm khoảng 66.89% kích thước so với F16 nhưng mất 5 điểm phần trăm pass^k. Chat template được lưu trong GGUF và tất cả các model được đánh giá trên cùng task IDs.

## 5 · Điều chúng tôi chưa chắc

Kết quả chỉ dựa trên 20 dev tasks cho mỗi contract, k=3 và một training seed (21). Chưa đánh giá trên nhiều seed, model khác hoặc dữ liệu logistics thực tế. Training sử dụng GPU, còn GGUF round-trip được cấu hình chạy CPU; chưa có benchmark inference chuyên biệt để so sánh tốc độ và mức sử dụng tài nguyên.
