# Marketing Claims Audit — EvalMate
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 08/05/2026
**Tình huống:** Bạn là Quang Linh Vlogs tháng 2/2025 — chưa bị bắt. Rà soát toàn bộ claim trước khi quá muộn.
**Nguồn rà soát:** Twitter Pitch + Pitch Memo + OKRs + Investor Package

---

## Bảng Rà Soát — 4 Cột

| # | Câu gốc | Mức | Evidence hiện có | Honest Version |
|---|---------|-----|-----------------|----------------|
| 1 | *"DAR đạt 70% (sửa < 5p)"* | **C** | Chưa có user thật. Con số từ kỳ vọng nội bộ, không có A/B test, không có log chỉnh sửa thực tế | *"Mục tiêu DAR: 70% bản nháp chỉ cần sửa dưới 5 phút — đang đo lường với 100 GV đầu tiên"* |
| 2 | *"LTV/CAC 10×"* | **C** | Chưa có 1 paying user nào. LTV/CAC được tính từ assumptions trong spreadsheet, không phải đo từ cohort thực | *"LTV/CAC dự phóng: 10× (giả định Churn 5%/tháng, ARPU 200K, CAC 200K — chưa có dữ liệu thực tế)"* |
| 3 | *"Domain-learning flywheel giúp AI ngày càng viết đúng văn phong sư phạm Việt Nam"* | **C** | Tech stack hiện tại là GPT-4o API thuần. Không có pipeline fine-tuning, không có RLHF, không có feedback loop nào trong PRD hoặc codebase | *"Roadmap Q3/2026: Xây dựng feedback loop từ hành vi chỉnh sửa của GV — chưa triển khai"* |
| 4 | *"Mỗi kỳ, GV tiểu học VN mất ~13 giờ viết 378 nhận xét TT27"* | **A** | Tính được: 9 loại × 42 HS × 2 phút = 756 phút ≈ 12.6 giờ. Công thức rõ ràng, có thể verify | Giữ nguyên — có cơ sở tính toán |
| 5 | *"Review batch xong trong < 3 giờ"* | **B** | Chưa có user test thực tế. Tuy nhiên có thể chứng minh được bằng user testing với 5 GV | *"Dự kiến < 3 giờ — đang xác nhận qua user testing với giáo viên thực tế"* |
| 6 | *"EvalMate tạo draft chuẩn 9 trường TT27"* | **A** | Có file JSON tiêu chí TT27 từng khối lớp. Có thể demo trực tiếp. Đây là tính năng đã xây | Giữ nguyên — có thể demo |
| 7 | *"Gọi 500M VND seed"* | **B** | Con số gọi vốn hợp lệ. Nhưng khi kết hợp với LTV/CAC 10× chưa có bằng chứng → rủi ro Điều 198 + Luật Chứng khoán nếu NĐT là tổ chức | Tách bạch rõ trong pitch: slide nào là "đã đo", slide nào là "dự phóng" |
| 8 | *"100 GV × ≥ 2.000 bản nháp tháng đầu"* | **B** | Là OKR nội bộ, chưa đạt. Rủi ro nếu dùng làm claim marketing với khách hàng | Chỉ dùng trong tài liệu nội bộ/investor, không dùng trong marketing với GV |
| 9 | *"NPS ≥ 80 & 0 lỗi sai quy định Bộ GD"* | **B** | Là OKR mục tiêu, chưa đo được. "0 lỗi sai quy định" là cam kết rủi ro cao nếu AI hallucinate | *"Cam kết: mọi nhận xét qua review bắt buộc của GV trước khi nộp trường"* |
| 10 | *"Insight cốt lõi: Ngưỡng chấp nhận AI ở tốc độ chỉnh sửa"* | **A** | Là insight từ nghiên cứu hành vi người dùng — có thể defend là hypothesis được validate bởi thiết kế sản phẩm | Giữ nguyên — là framing, không phải claim đo lường |

---

## Tổng Kết Phân Loại

| Mức | Số claim | Hành động |
|-----|----------|-----------|
| **A — Chứng minh được** | 3 câu (#4, #6, #10) | Giữ nguyên, lưu evidence vào hồ sơ |
| **B — Chưa chứng minh nhưng có thể** | 4 câu (#5, #7, #8, #9) | Gắn disclaimer "dự kiến / đang đo lường", có deadline validate |
| **C — Thổi phồng — vùng Điều 198** | 3 câu (#1, #2, #3) | **Sửa ngay trước khi pitch tiếp theo** |

---

## Hành Động Ngay Tuần Này

**3 câu Mức C — sửa trước khi pitch tiếp theo:**

1. **DAR 70%** → Thêm footnote: *"Mục tiêu — đang đo lường với cohort đầu tiên. Dự kiến validate tháng [X]."*
2. **LTV/CAC 10×** → Thêm slide riêng: "Unit Economics — Dự phóng" với bảng assumptions rõ ràng. Không để NĐT hiểu là đã đo thực tế.
3. **Domain flywheel** → Chuyển xuống slide Roadmap Q3/2026. Xóa khỏi section "Lợi thế cạnh tranh hiện tại."

**Kiểm tra cuối:** Sau khi sửa 3 câu trên, trang giới thiệu EvalMate vẫn convert được vì vẫn còn: "25h/năm → < 3 giờ", "Draft chuẩn 9 trường TT27", "Export VnEdu/SMAS" — đây là value proposition thật, không cần thổi phồng.

---

*File này là bằng chứng founder đã rà soát claim marketing theo Điều 198 BLHS. Lưu kèm timestamp và chữ ký founder.*
**Founder ký xác nhận:** Tạ Thị Thùy Dương | 08/05/2026
