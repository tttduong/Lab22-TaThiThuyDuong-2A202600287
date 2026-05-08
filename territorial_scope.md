# Territorial Scope & Compliance Deadlines — EvalMate
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 08/05/2026
**Mục đích:** Xác định luật nào áp dụng + 4 deadline cụ thể phải nhớ

---

## Câu Hỏi 1: Có User EU Không?

**Trả lời: KHÔNG — hiện tại.**

- Target market: Giáo viên tiểu học Việt Nam, tập trung HN & HCM
- Không có kế hoạch mở rộng EU trong 12 tháng tới
- Roadmap LATER (Digital Companion Zalo) cũng chỉ trong thị trường VN

**Kết quả:** EU AI Act **KHÔNG áp dụng** ngay lúc này.

⚠️ **Lưu ý theo dõi:** Nếu có bất kỳ 1 user EU nào (kể cả GV người Việt đang sống tại EU) → EU AI Act áp dụng ngay lập tức. Review lại câu hỏi này mỗi quý.

---

## Câu Hỏi 2: Dữ Liệu Việt Nam?

**Trả lời: CÓ — và đây là nhóm dữ liệu nhạy cảm nhất.**

**5 loại dữ liệu cá nhân đang xử lý:**

| # | Loại dữ liệu | Chủ thể | Mức độ nhạy cảm |
|---|-------------|---------|-----------------|
| 1 | Tên học sinh | Trẻ em 6–11 tuổi (người chưa thành niên) | 🔴 Đặc biệt cao |
| 2 | Điểm số các môn học | Trẻ em 6–11 tuổi | 🔴 Cao |
| 3 | Ghi chú hành vi/thái độ/sự kiện (Daily Notes) | Trẻ em 6–11 tuổi | 🔴 Đặc biệt cao |
| 4 | Thông tin trường/lớp/giáo viên | Giáo viên (người lớn) | 🟡 Trung bình |
| 5 | Tài khoản đăng nhập GV (email/SĐT) | Giáo viên (người lớn) | 🟡 Trung bình |

**Có chuyển dữ liệu ra nước ngoài không?**

**CÓ — mỗi lần GV bấm "Sinh nhận xét":**
- Tên HS + điểm + ghi chú hành vi → gửi sang **OpenAI API (server Mỹ)**
- Hoặc **Anthropic API (server Mỹ)**
- Railway hosting: server đặt tại **Mỹ** → SQL Server cũng ở ngoài VN

**Kết quả:** PDPL 91/2025/QH15 **ÁP DỤNG ĐẦY ĐỦ** + **Cần CTIA** (Đánh giá tác động chuyển dữ liệu ra nước ngoài).

---

## Câu Hỏi 3: Tầng Rủi Ro Theo Luật AI VN Điều 9?

**Trả lời: TẦNG CAO**

**Lập luận 1 câu:**
> EvalMate dùng AI để **đánh giá học sinh** — sinh nhận xét về năng lực, phẩm chất, kết quả học tập của trẻ em theo Thông tư 27 — tác động trực tiếp đến quyền giáo dục và hồ sơ học bạ chính thức của trẻ, thuộc lĩnh vực **giáo dục** nêu tại Điều 9 Khoản 1 Luật AI VN 134/2025/QH15 → **Tầng Cao**.

**Đối chiếu Điều 9:**
- Lĩnh vực giáo dục ✅
- AI tác động đáng kể đến quyền cơ bản (quyền giáo dục của trẻ) ✅
- Output AI đi vào hồ sơ chính thức (học bạ, VnEdu/SMAS) ✅

**Nghĩa vụ của Tầng Cao (phải làm ngay):**
1. Đánh giá phù hợp (Conformity Assessment)
2. Đăng ký CSDL AI quốc gia qua cổng Bộ KH&CN
3. Giám sát con người bắt buộc — GV phải ký xác nhận từng nhận xét
4. Lưu log mỗi lần AI sinh output
5. Cơ chế báo cáo sự cố

---

## 4 Mốc Deadline Phải Nhớ

| # | Deadline | Sự kiện | Việc EvalMate phải làm |
|---|----------|---------|----------------------|
| 1 | **1/1/2026** *(đã qua)* | PDPL 91/2025/QH15 có hiệu lực | ⚠️ Đang vi phạm nếu chưa có DPIA + CTIA. Nộp ngay trong tháng 5/2026 |
| 2 | **1/3/2026** *(đã qua)* | Luật AI VN 134/2025/QH15 có hiệu lực | ⚠️ Đang vận hành mà chưa đăng ký Tầng Cao. Thông báo Bộ KH&CN ngay |
| 3 | **2/8/2026** *(còn ~3 tháng)* | EU AI Act — High-risk hiệu lực đầy đủ | Nếu có user EU trước ngày này → phải compliant đầy đủ. Review quý Q3/2026 |
| 4 | **1/3/2027** *(còn ~10 tháng)* | Hết ân hạn Luật AI VN cho non-health/edu/finance | EvalMate thuộc **giáo dục** → KHÔNG được hưởng ân hạn này. Deadline thực tế là 1/3/2026 (đã qua) |

---

## Tóm Tắt: Luật Áp Dụng cho EvalMate

| Luật | Áp dụng? | Mức độ |
|------|----------|--------|
| Luật AI VN 134/2025/QH15 | ✅ CÓ | Tầng Cao — đăng ký ngay |
| PDPL 91/2025/QH15 | ✅ CÓ | Đầy đủ — DPIA + CTIA |
| Nghị định 13/2023/NĐ-CP | ✅ CÓ | Dữ liệu trẻ em đặc biệt nhạy cảm |
| BLHS Điều 198 | ✅ Rủi ro | 3 claim đang ở Mức C |
| BLHS Điều 324 | ✅ Rủi ro thấp | Không xử lý thanh toán, nhưng cần log abuse |
| EU AI Act | ❌ Chưa | Review mỗi quý |
| GDPR | ❌ Chưa | Review khi có user EU |

---

*File này là bằng chứng founder đã thực hiện territorial scope assessment theo yêu cầu Luật AI VN và PDPL.*
**Founder ký xác nhận:** Tạ Thị Thùy Dương | 08/05/2026
