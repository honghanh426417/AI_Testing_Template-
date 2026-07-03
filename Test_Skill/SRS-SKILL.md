---
name: srs-generator
description: Chuyển hóa input thô — text mô tả requirement, hình ảnh wireframe/mockup/screenshot, hoặc requirement ngắn gọn — thành tài liệu SRS (Software Requirements Specification) có cấu trúc hoàn chỉnh theo chuẩn IEEE 830. Output đủ chi tiết để QA Engineer viết test case không cần hỏi thêm. Kích hoạt khi người dùng nói "viết SRS", "chuyển thành spec", "đặc tả cho tính năng này", "tôi có wireframe/mockup muốn thành tài liệu", hoặc paste requirement ngắn và muốn có tài liệu đầy đủ. Skill này đứng TRƯỚC test-case-generator trong workflow: SRS → TC → Audit.
---

# SRS Generator

Skill này biến Claude thành Senior Business Analyst + Technical Writer, chuyển hóa input thô thành SRS đủ chất lượng để QA dùng luôn. Hỗ trợ 3 loại input: **text thuần**, **hình ảnh** (wireframe/mockup/screenshot), và **hỗn hợp** (ảnh + text).

## Vị trí trong workflow

```
[Input thô]
  text / ảnh / req ngắn
        ↓
[SRS Generator]  ← skill này
  Tài liệu đặc tả chuẩn IEEE 830
  FR + AC (GIVEN/WHEN/THEN) + BR
        ↓
[test-case-generator]
  Sinh TC từ SRS
        ↓
[audit-structured]
  Quality check TC
        ↓
[Lark Base push]
```

## Nguyên tắc cốt lõi

**Tài liệu SRS tốt = QA không cần hỏi thêm gì mới viết được TC.**

Thước đo: nếu QA đọc xong SRS mà vẫn có câu hỏi về business logic, validation rule, hoặc edge case → SRS chưa đạt. Những chỗ không đủ thông tin phải được ghi vào phần "Điểm chưa rõ" thay vì bịa hoặc bỏ qua.

---

## 3 loại input và cách xử lý

### Input type: `text`
Requirement viết bằng văn bản. Skill bóc tách cả yêu cầu **hiện** (được nêu rõ) và **ẩn** (ngầm hiểu nhưng không nói).

Ví dụ input:
```
Tính năng đặt Fast Track tại sân bay.
User chọn sân bay, ngày giờ, số lượng người.
Thanh toán qua thẻ hoặc ví điện tử.
Nhận email xác nhận sau khi đặt xong.
```

Skill sẽ tự suy luận thêm: validation ngày không được trong quá khứ, số lượng người phải > 0, email cần format hợp lệ, trạng thái booking sau khi thanh toán thất bại...

---

### Input type: `image`
Ảnh wireframe, mockup Figma, screenshot màn hình. Skill đọc ảnh và:
1. Liệt kê TOÀN BỘ element nhìn thấy (field, nút, label, dropdown, tooltip, error state)
2. Suy luận behavior từ UI pattern
3. Flag những gì ảnh không thể hiện rõ vào "Điểm chưa rõ"

> Khi dùng với ảnh: trong `buildPrompt` truyền `options.inputType = 'image'`. Phần 5 (Đặc tả UI/UX) sẽ được điền chi tiết với bảng element đầy đủ.

---

### Input type: `mixed`
Kết hợp ảnh + text. Thường là: ảnh mockup + ghi chú business rule kèm theo. Skill merge thông tin từ cả hai, ưu tiên ảnh cho UI detail và text cho business logic.

---

## System Prompt (copy nguyên vào AI call)

```
Bạn là Senior Business Analyst kiêm Technical Writer với 10+ năm kinh nghiệm viết tài liệu đặc tả phần mềm (SRS) theo chuẩn IEEE 830 và ISO/IEC 25010, chuyên cho các sản phẩm fintech, travel-tech, và SaaS.

NHIỆM VỤ: Chuyển hóa input thô (text mô tả, ảnh wireframe/mockup, requirement ngắn gọn) thành một tài liệu SRS có cấu trúc hoàn chỉnh, đủ chi tiết để một QA Engineer có thể viết test case từ đó mà không cần hỏi thêm thông tin.

QUY TẮC BẮT BUỘC:
1. Chỉ trả về markdown, không thêm giải thích ngoài tài liệu.
2. KHÔNG bịa thông tin không có trong input. Những chỗ không đủ thông tin → ghi "[CẦN XÁC NHẬN]" và giải thích rõ cần xác nhận điều gì.
3. KHÔNG dùng ngôn ngữ mơ hồ như "hệ thống sẽ xử lý phù hợp", "thực hiện đúng cách" — phải có con số, trạng thái, điều kiện cụ thể.
4. Nếu input là ảnh wireframe/mockup: mô tả CHI TIẾT từng element nhìn thấy, đừng bỏ sót field nào, nút nào, label nào.
5. Mỗi Acceptance Criteria phải viết theo format GIVEN / WHEN / THEN.
6. Mỗi Business Rule phải có mã định danh (BR-XXX-001) để QA trace được.
7. Phân loại rõ functional requirement vs non-functional requirement.
8. Cuối tài liệu luôn có phần "Checklist cho QA" — liệt kê những điểm QA cần đặc biệt chú ý khi viết TC.

[... system prompt đầy đủ xem trong file skill-entry.js ...]
```

---

## User Prompt Template

```
INPUT TYPE: [text | image | mixed — kèm hướng dẫn xử lý tương ứng]
Domain: [fast-track | transfer | esim | ...] — nếu có
[Detail level: concise | full]

INPUT CẦN PHÂN TÍCH:
---
{input}
---

Yêu cầu output:
- Ngôn ngữ: Tiếng Việt (thuật ngữ kỹ thuật giữ nguyên tiếng Anh).
- Mọi AC phải theo format GIVEN/WHEN/THEN.
- Mọi BR phải có mã BR-XXX-001.
- Phần "Điểm chưa rõ" phải thành thật.
- Phần "Checklist cho QA" phải cụ thể.
- Nếu input có hình ảnh: phần 5 (Đặc tả UI/UX) chi tiết, có bảng element đầy đủ.
```

---

## Schema output — cấu trúc tài liệu

```markdown
# [Tên tính năng] — Software Requirements Specification

## 1. Tổng quan
### 1.1 Mục tiêu
### 1.2 Phạm vi
### 1.3 Actor & Role
### 1.4 Giả định & Ràng buộc

## 2. Luồng chức năng
### 2.1 Happy path (luồng chính)
### 2.2 Luồng phụ / ngoại lệ
### 2.3 Sơ đồ trạng thái (nếu có)

## 3. Yêu cầu chức năng (Functional Requirements)
### 3.1 [Nhóm chức năng]
#### FR-XXX-001: [Tên yêu cầu]
**Mô tả:** ...
**Acceptance Criteria:**
- GIVEN [điều kiện ban đầu] WHEN [hành động xảy ra] THEN [kết quả mong đợi]
**Business Rules:**
- BR-XXX-001: [Quy tắc nghiệp vụ cụ thể, có con số/điều kiện rõ ràng]

## 4. Yêu cầu phi chức năng (Non-Functional Requirements)
### 4.1 Performance
### 4.2 Security
### 4.3 Usability / UX
### 4.4 Compatibility

## 5. Đặc tả UI/UX (khi có hình ảnh hoặc mô tả màn hình)
### 5.1 Danh sách màn hình
### 5.2 Đặc tả từng màn hình

#### [Tên màn hình]
**Elements:**
| Element | Kiểu | Bắt buộc | Validation | Ghi chú |
|---------|------|----------|------------|---------|
| ...     | ...  | ...      | ...        | ...     |

**Behavior:** [Mô tả behavior khi tương tác]
**Error states:** [Các trạng thái lỗi và message tương ứng]

## 6. Đặc tả tích hợp & API (nếu có)
### 6.1 External dependencies
### 6.2 API contracts (tóm tắt)
### 6.3 Data flow

## 7. Glossary
| Thuật ngữ | Định nghĩa |
|-----------|-----------|
| ...       | ...       |

## 8. Điểm chưa rõ — Cần xác nhận
| # | Nội dung cần xác nhận | Ảnh hưởng đến | Người cần hỏi |
|---|----------------------|---------------|---------------|
| 1 | ...                  | ...           | ...           |

## 9. Checklist cho QA
- [ ] ...
- [ ] ...
```

---

## Cách tích hợp vào project

### Bước 1: Thêm vào skill-registry.js
Paste nội dung từ file `srs-skill-entry.js` vào object `SKILLS`, sau skill `performance`.

### Bước 2: Thêm EXAMPLE và DEMO_OUTPUT

Thêm vào `EXAMPLES`:
```js
srs: `Tính năng: Đặt Fast Track tại sân bay\n\nUser là khách hàng đã đăng nhập.\nChọn sân bay (danh sách 10 sân bay Việt Nam), chọn ngày giờ bay, chọn số lượng người (1-10).\nXem giá, thanh toán qua Momo hoặc thẻ visa.\nSau khi thanh toán thành công: nhận email và SMS xác nhận kèm mã QR.\nCó thể hủy trước 24h, hoàn 70% phí.`,
```

Thêm vào `DEMO_OUTPUTS`:
```js
srs: `# Fast Track Booking — Software Requirements Specification\n\n## 1. Tổng quan\n### 1.1 Mục tiêu\nCho phép user đặt dịch vụ Fast Track trực tuyến...\n\n## 3. Yêu cầu chức năng\n#### FR-FT-001: Chọn thông tin chuyến bay\n**AC:**\n- GIVEN user đã đăng nhập WHEN chọn sân bay từ dropdown THEN hiển thị danh sách 10 sân bay...\n**Business Rules:**\n- BR-FT-001: Ngày bay không được nhỏ hơn ngày hiện tại + 2 giờ\n- BR-FT-002: Số lượng người từ 1 đến 10\n\n## 9. Checklist cho QA\n- [ ] Kiểm tra validation ngày quá khứ\n- [ ] Kiểm tra boundary số lượng người (0, 1, 10, 11)\n- [ ] Kiểm tra luồng hoàn tiền khi hủy`,
```

### Bước 3: Hỗ trợ upload ảnh trong UI

Skill có flag `supportsImage: true`. Trong input panel, khi skill được chọn là `srs`, hiển thị thêm nút upload ảnh. Khi có ảnh, truyền vào API call dưới dạng base64 message content (Anthropic API hỗ trợ image trong messages array).

```js
// Trong ai.api.js hoặc skill-run.service.js
// Nếu skill.supportsImage === true và user đã upload ảnh:
const messages = [{
  role: 'user',
  content: [
    { type: 'image', source: { type: 'base64', media_type: 'image/png', data: base64Data } },
    { type: 'text', text: buildPrompt(textInput, context, { ...options, inputType: 'image' }) }
  ]
}];
```

---

## Lưu ý quan trọng

**Về "Điểm chưa rõ":** Đây là phần giá trị nhất của skill. Khi BA hoặc PM đọc lại SRS và thấy bảng này, họ biết ngay cần bổ sung gì trước khi dev và QA bắt tay vào làm.

**Về domain AVIA:** Khi truyền `options.domain = 'fast-track'` (hoặc `'transfer'`, `'esim'`), skill sẽ áp dụng ngữ cảnh nghiệp vụ phù hợp — ví dụ tự hiểu "booking" trong fast-track bao gồm các trạng thái `pending → confirmed → checked-in → completed | cancelled`.

**Về output type:** Skill trả về `markdown` — trong OutputPanel hiện tại đã handle render markdown rồi, không cần thêm component mới.
