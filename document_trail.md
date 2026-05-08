# Document Trail — Hồ Sơ Chứng Cứ Founder EvalMate
**Tác giả:** Tạ Thị Thùy Dương | **Ngày:** 08/05/2026
**Tình huống:** Bạn là Shark Bình tháng 5/2020 — chưa bị truy tố. Build hồ sơ để khi cơ quan điều tra hỏi, bạn chứng minh được mình đã thẩm định.

---

## Bảng 5 Loại Hồ Sơ

| # | Loại hồ sơ | Mục đích bảo vệ | Tình trạng | Deadline build |
|---|-----------|-----------------|------------|----------------|
| 1 | **Nhật ký kiểm thử claim AI** | Chống Điều 198 kiểu Kera — chứng minh đã test trước khi claim | ✗ CHƯA CÓ | **15/05/2026** |
| 2 | **Hồ sơ rà soát điều khoản vendor** | Chống rủi ro vendor + vi phạm điều khoản OpenAI/Anthropic ToS | ✗ CHƯA CÓ | **20/05/2026** |
| 3 | **Nhật ký giám sát giao dịch bất thường** | Chống Điều 324 kiểu Pips — chứng minh đã phát hiện + xử lý abuse | ✗ CHƯA CÓ | **20/05/2026** |
| 4 | **DPIA / CTIA đã nộp** | Tuân thủ PDPL Điều 30 — chứng minh đã đánh giá tác động dữ liệu | ✗ CHƯA CÓ | **30/05/2026** *(60 ngày từ ngày có user đầu tiên — đang vi phạm nếu đã có user)* |
| 5 | **Phê duyệt nội dung marketing** | Chống Điều 198 — founder ký xác nhận trước mỗi lần publish | ✓ ĐÃ CÓ một phần | File `marketing_claims_audit.md` ngày 08/05/2026 là bắt đầu. Cần quy trình định kỳ |

---

## TOP 1 Ưu Tiên: DPIA / CTIA (Hồ Sơ #4)

**Lý do:**
> EvalMate đang chuyển dữ liệu trẻ em (tên, điểm, ghi chú hành vi) sang OpenAI/Anthropic server tại Mỹ mỗi lần GV bấm "Sinh nhận xét" — mà chưa có CTIA. PDPL đã có hiệu lực từ 1/1/2026. Nếu đã có user → đang vi phạm từng ngày. Phạt 10× doanh thu vi phạm theo Điều 8.

---

## Template 1 Tuần — Build DPIA + CTIA

### DPIA — Đánh Giá Tác Động Xử Lý Dữ Liệu Cá Nhân

```
DPIA — EvalMate | Phiên bản 1.0 | Ngày: [XX/XX/2026]

1. MÔ TẢ XỬ LÝ DỮ LIỆU
   - Loại dữ liệu: Tên HS, điểm số, ghi chú hành vi (trẻ em 6-11 tuổi)
   - Mục đích: Sinh nhận xét học bạ theo TT27
   - Bên xử lý: EvalMate (controller) + OpenAI/Anthropic (processor)
   - Thời gian lưu: [X] ngày sau khi export

2. ĐÁNH GIÁ RỦI RO
   - Rủi ro 1: Dữ liệu HS lộ qua API breach → Mức cao
   - Rủi ro 2: OpenAI/Anthropic dùng data để train → Mức trung bình
   - Rủi ro 3: Railway server bị tấn công → Mức cao

3. BIỆN PHÁP GIẢM THIỂU
   - Anonymize tên HS trước khi gửi API (dùng ID thay tên thật)
   - Ký DPA với OpenAI/Anthropic (Data Processing Agreement)
   - Mã hóa AES-256 tại SQL Server

4. KẾT LUẬN: [Chấp nhận rủi ro / Cần biện pháp bổ sung]
5. NGƯỜI PHÊ DUYỆT: Tạ Thị Thùy Dương | Ngày: [XX/XX/2026]
```

### CTIA — Đánh Giá Tác Động Chuyển Dữ Liệu Ra Nước Ngoài

```
CTIA — EvalMate | Phiên bản 1.0 | Ngày: [XX/XX/2026]

1. BÊN NHẬN DỮ LIỆU: OpenAI Inc. (San Francisco, CA, USA) + Anthropic PBC (USA)
2. LOẠI DỮ LIỆU CHUYỂN: Tên HS, điểm, ghi chú (đã anonymize thành ID)
3. CƠ SỞ PHÁP LÝ: OpenAI Data Processing Agreement + ToS tại openai.com/policies
4. BIỆN PHÁP BẢO VỆ: Anonymization + Encryption in transit (HTTPS)
5. QUYỀN CHỦ THỂ DỮ LIỆU: GV có thể xóa dữ liệu qua [link xóa tài khoản]
6. NGƯỜI PHÊ DUYỆT: Tạ Thị Thùy Dương | Ngày: [XX/XX/2026]
```

**Người chịu trách nhiệm:** Tạ Thị Thùy Dương (Founder kiêm DPO tạm thời)
**Tần suất cập nhật:** 1 lần khi setup + mỗi khi đổi vendor hoặc luồng dữ liệu

---

## Kế Hoạch Build 5 Hồ Sơ — 4 Tuần Tới

| Tuần | Việc làm | Output |
|------|----------|--------|
| Tuần 1 (08–15/05) | Build Nhật ký kiểm thử claim AI | File `ai_claim_test_log.md` — log DAR test với 5 GV đầu tiên |
| Tuần 2 (15–20/05) | Đọc ToS OpenAI + Anthropic + Railway. Ký DPA | File `vendor_tos_review.md` + DPA signed |
| Tuần 2 (15–20/05) | Setup Nhật ký giám sát bất thường | PostHog event log + weekly review checklist |
| Tuần 3 (20–30/05) | Nộp DPIA + CTIA | 2 file PDF nộp Bộ Công an / cơ quan có thẩm quyền |
| Ongoing | Phê duyệt marketing: ký trước mỗi lần publish | `marketing_approval_[date].md` — founder ký |

---

*File này là bảo hiểm pháp lý dạng tài liệu. Khi cơ quan điều tra hỏi "bạn có biết dấu hiệu không?" — file này chứng minh bạn đã chủ động thẩm định.*
**Founder ký xác nhận:** Tạ Thị Thùy Dương | 08/05/2026
