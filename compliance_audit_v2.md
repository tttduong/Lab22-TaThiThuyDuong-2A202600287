# COMPLIANCE AUDIT — EVALMATE
**Ngày kiểm toán:** 08/05/2026 | **Kiểm toán viên:** AI Compliance Officer

---

## VI PHẠM 1: Claim "DAR 70% (sửa < 5 phút)" chưa có bằng chứng

**Luật áp dụng:** Bộ luật Hình sự Việt Nam
**Điều:** Điều 198 Khoản 2 (thu lợi bất chính từ thông tin sai sự thật)
**Bằng chứng trong sản phẩm:** *"DAR đạt 70% (sửa < 5p)"* — Twitter Pitch & Pitch Memo
**Pattern khớp với:** Vụ kẹo Kera — quảng cáo "1 viên = 1 đĩa rau" trong khi thực tế chất xơ chỉ 0.935%. EvalMate claim "70% GV sửa < 5 phút" nhưng MVP chưa có đủ user data để chứng minh con số này.
**Hành động sửa:**
- Gắn disclaimer rõ: *"Dựa trên thử nghiệm nội bộ với N giáo viên, tháng MM/YYYY"*
- Nếu chưa có data thực → đổi thành *"Mục tiêu DAR 70%"* hoặc *"Dự kiến < 5 phút chỉnh sửa"*
- Lưu file log test kết quả vào hồ sơ chứng cứ

**Hạn chót:** Ngay lập tức — claim đang live trên Twitter Pitch và Pitch Memo đang dùng để gọi vốn

---

## VI PHẠM 2: Claim "LTV/CAC 10×" không có cơ sở thực tế

**Luật áp dụng:** Bộ luật Hình sự Việt Nam
**Điều:** Điều 198 Khoản 1–2 (thông tin gian dối trong cung cấp dịch vụ)
**Bằng chứng trong sản phẩm:** *"LTV/CAC 10×"* — Twitter Pitch; *"Gọi 500M VND seed"* — dùng con số này để thuyết phục nhà đầu tư rót tiền
**Pattern khớp với:** Vụ kẹo Kera — các bị cáo "biết rõ là không biết" nhưng vẫn đưa số liệu ra để bán hàng. EvalMate chưa có 50 paying users, chưa có LTV thực → LTV/CAC 10× là ước tính, không phải đo lường thực tế.
**Hành động sửa:**
- Đổi thành *"LTV/CAC mục tiêu: 10× (dự phóng)"* với footnote mô hình tính
- Lưu spreadsheet tính toán assumptions vào hồ sơ founder
- Tách bạch rõ "đã đo được" vs "dự phóng" trong mọi tài liệu pitch

**Hạn chót:** Trước buổi pitch tiếp theo — đây là rủi ro cả Điều 198 lẫn Luật Chứng khoán nếu nhà đầu tư là tổ chức

---

## VI PHẠM 3: Claim "Domain-learning flywheel" và "AI ngày càng viết đúng" — chưa có cơ chế thực

**Luật áp dụng:** Bộ luật Hình sự Việt Nam
**Điều:** Điều 198 Khoản 1
**Bằng chứng trong sản phẩm:** *"Domain-learning flywheel giúp AI ngày càng viết đúng văn phong sư phạm Việt Nam"* — Pitch Memo; *"Vòng lặp học tập từ hành vi chỉnh sửa của giáo viên"* — Moat claim
**Pattern khớp với:** Vụ kẹo Kera — claim tính năng không tồn tại thực tế. PRD không đề cập bất kỳ cơ chế fine-tuning, RLHF, hay feedback loop nào. Tech stack hiện tại là GPT-4o API thuần — không có pipeline học từ chỉnh sửa của GV.
**Hành động sửa:**
- Xóa hoặc gắn nhãn *"Roadmap Q3/2026 — chưa triển khai"*
- Nếu muốn giữ làm moat claim → build log chỉnh sửa thực sự vào DB, có kế hoạch fine-tune rõ ràng
- Không dùng làm điểm bán hàng đến khi có cơ chế thật

**Hạn chót:** Trước lần pitch tiếp theo

---

## VI PHẠM 4: Chuyển dữ liệu cá nhân trẻ em ra nước ngoài — chưa có CTIA

**Luật áp dụng:** Luật Bảo vệ Dữ liệu Cá nhân 91/2025/QH15
**Điều:** Điều 30 Khoản 2 + Điều 8 (phạt 10× doanh thu vi phạm)
**Bằng chứng trong sản phẩm:** *"Data gửi sang OpenAI/Anthropic API (ra khỏi lãnh thổ VN) kèm JSON tiêu chí TT27"*; *"Dữ liệu cá nhân đang xử lý: Tên học sinh (người chưa thành niên), điểm số, ghi chú hành vi/thái độ"* — Data Flow
**Pattern khớp với:** Vụ rò rỉ CIC 9/2025 — 52 triệu hồ sơ bị bán, phạt 10× doanh thu. EvalMate đang chuyển PII của **trẻ em** (nhóm được bảo vệ đặc biệt theo NĐ 13/2023) sang server Mỹ mỗi lần GV bấm "Sinh nhận xét" — không có CTIA (Đánh giá tác động chuyển dữ liệu) nào được nộp.
**Hành động sửa:**
- Nộp CTIA trong vòng 60 ngày kể từ ngày bắt đầu xử lý (deadline đã qua nếu đã có user)
- Cập nhật Privacy Policy: liệt kê rõ OpenAI/Anthropic là bên nhận dữ liệu, server tại Mỹ
- Xem xét anonymize dữ liệu trước khi gửi API (thay tên HS bằng ID, bỏ tên trường)
- Lấy consent rõ ràng từ GV về việc dữ liệu HS ra nước ngoài

**Hạn chót:** 60 ngày từ ngày có user đầu tiên — **nếu đã có user: vi phạm đang xảy ra**

---

## VI PHẠM 5: Không có cơ chế xin phép xử lý dữ liệu trẻ em

**Luật áp dụng:** Luật Bảo vệ Dữ liệu Cá nhân 91/2025/QH15 + Nghị định 13/2023/NĐ-CP
**Điều:** Điều 30 Khoản 1 + Điều 21 NĐ 13/2023 (dữ liệu nhạy cảm của trẻ em dưới 16 tuổi)
**Bằng chứng trong sản phẩm:** *"Tên học sinh (người chưa thành niên), điểm số, ghi chú hành vi/thái độ, thông tin trường/lớp/GV. Toàn bộ là PII của trẻ em"* — Data Flow; *"Authentication: chưa rõ (OTP SĐT đang plan)"* — Tech Stack
**Pattern khớp với:** Vụ CIC — xử lý dữ liệu không đúng quy trình. Dữ liệu học sinh tiểu học (6–11 tuổi) thuộc nhóm **đặc biệt nhạy cảm** theo pháp luật VN. EvalMate không có: (1) consent của phụ huynh, (2) ủy quyền từ nhà trường, (3) DPO được chỉ định.
**Hành động sửa:**
- Yêu cầu GV upload văn bản ủy quyền từ Ban giám hiệu trước khi dùng
- Thêm điều khoản sử dụng: GV chịu trách nhiệm pháp lý về consent phụ huynh
- Chỉ định DPO (ân hạn 5 năm nhưng cần ghi nhận nội bộ ngay)
- Nộp DPIA trong 60 ngày

**Hạn chót:** Trước khi scale lên 100 GV — hiện tại ở giai đoạn nhỏ còn xử lý được

---

## VI PHẠM 6: Chưa phân loại tầng rủi ro AI — có thể là Tầng Cao

**Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
**Điều:** Điều 9 Khoản 1 (phân loại bắt buộc) + Điều 18 (nghĩa vụ tầng cao)
**Bằng chứng trong sản phẩm:** *"AI sinh nhận xét môn học + đánh giá năng lực/phẩm chất theo TT27"*; *"OKR: 0 lỗi sai quy định Bộ GD"* — PRD & OKR. EvalMate dùng AI để **đánh giá học sinh** — tác động trực tiếp đến quyền giáo dục của trẻ em, thuộc lĩnh vực giáo dục → **Tầng Cao** theo Điều 9.
**Hành động sửa:**
- Tự phân loại chính thức: điền form Tầng Cao
- Thông báo Bộ KH&CN qua cổng AI quốc gia (bắt buộc với Tầng Cao)
- Bổ sung: (1) Giám sát con người bắt buộc — GV phải ký xác nhận mỗi nhận xét, (2) Lưu log mỗi lần AI sinh output, (3) Cơ chế báo cáo sự cố
- Không được để AI tự động export mà không qua review bước GV

**Hạn chót:** 1/3/2026 — Luật đã có hiệu lực, **EvalMate đang vận hành mà chưa đăng ký = vi phạm ngay lúc này**

---

## VI PHẠM 7: Vendor AI nước ngoài không có đại diện pháp lý tại Việt Nam

**Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15 + Luật BVDLCN 91/2025/QH15
**Điều:** Điều 9 Khoản 3 Luật AI VN (vendor nước ngoài phải có đại diện tại VN) + Điều 30 PDPL
**Bằng chứng trong sản phẩm:** *"LLM: OpenAI GPT-4o / Anthropic Claude API (vendor nước ngoài, data đi ra ngoài VN)"*; *"Hosting: Railway (server đặt tại Mỹ)"* — Tech Stack
**Pattern khớp với:** Vụ Mr Pips / Shark Bình — Ngân Lượng tiếp tục xử lý thanh toán qua hệ thống có dấu hiệu vi phạm vì hưởng lợi. EvalMate đang hưởng lợi từ OpenAI/Anthropic nhưng hai vendor này chưa có đại diện pháp lý tại VN theo yêu cầu Luật AI VN Điều 9 — nếu xảy ra sự cố, founder EvalMate là người chịu trách nhiệm đầu tiên với cơ quan VN, không phải OpenAI.
**Hành động sửa:**
- Lưu hồ sơ: Terms of Service của OpenAI/Anthropic, Data Processing Agreement (DPA)
- Kiểm tra định kỳ xem OpenAI/Anthropic đã có đại diện tại VN chưa (cập nhật hằng quý)
- Chuẩn bị phương án backup vendor trong nước (VinAI, FPT AI) nếu quy định siết
- Ghi rõ trong Privacy Policy: dữ liệu được xử lý bởi OpenAI Inc. (Mỹ) theo ToS tại [link]

**Hạn chót:** Hằng quý review — hiện tại ghi nhận rủi ro vào hồ sơ ngay tuần này

---

## TỔNG KẾT — TOP 5 VI PHẠM NGHIÊM TRỌNG NHẤT

| Thứ tự | Vi phạm | Mức độ | Hành động ngay tuần này |
|---|---|---|---|
| 1 | **VI PHẠM 4** — CTIA chưa nộp, dữ liệu trẻ em đang ra nước ngoài | 🔴 Đang xảy ra | Nộp CTIA + anonymize data trước khi gửi API |
| 2 | **VI PHẠM 6** — Chưa phân loại Tầng Cao, Luật AI VN đã hiệu lực | 🔴 Đang xảy ra | Thông báo Bộ KH&CN qua cổng AI quốc gia |
| 3 | **VI PHẠM 5** — Không có ủy quyền xử lý dữ liệu học sinh | 🟠 Rủi ro cao | Thêm điều khoản ủy quyền BGH vào onboarding |
| 4 | **VI PHẠM 1** — DAR 70% chưa có bằng chứng | 🟠 Rủi ro cao | Gắn disclaimer hoặc xóa con số khỏi tài liệu công khai |
| 5 | **VI PHẠM 3** — Flywheel moat claim không có cơ chế thật | 🟡 Trung bình | Xóa khỏi Pitch Memo, chuyển sang Roadmap |

---

*Output này có thể email trực tiếp cho luật sư để review trong 30 phút. Các Điều luật trích dẫn đều đang có hiệu lực tính đến 08/05/2026.*
