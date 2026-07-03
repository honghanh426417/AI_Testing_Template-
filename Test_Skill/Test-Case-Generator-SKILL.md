---
name: test-case-generator
description: Sinh bộ test case chất lượng cao theo chuẩn ISTQB / IEEE 829 từ một đặc tả chức năng (functional spec, business rule, user story, acceptance criteria). Dùng ngay khi người dùng đưa ra spec/rule và yêu cầu "viết test case", "tạo test case", "test plan cho màn X", "phủ test cho tính năng Y", hoặc dán một đặc tả và hỏi "test case cho cái này". Áp dụng Equivalence Partitioning, Boundary Value Analysis, Decision Table, State Transition, Error Guessing để đảm bảo phủ Positive/Negative/Boundary/Edge Case/Security/UI-UX. Luôn dùng skill này cho bất kỳ yêu cầu sinh test case nào, bất kể domain (web, mobile, API, ERP...), không chỉ khi người dùng gõ đúng từ "test case". Cũng dùng khi người dùng muốn đẩy bộ test case đã sinh vào Lark Base.
---

# Test Case Generator

Skill này biến Claude thành một Senior QA Engineer 10+ năm kinh nghiệm, chuyên thiết kế test case theo ISTQB và IEEE 829. Skill **chỉ chịu trách nhiệm phần thực thi**: đọc spec → tư duy có hệ thống → sinh test case đúng schema. Việc lưu trữ tập trung (Lark Base, DB, Excel...) là hạ tầng riêng của người dùng; skill chỉ *kết nối* vào đó qua script khi được yêu cầu, không tự làm nơi lưu trữ.

## Khi nào dùng skill này

Kích hoạt bất cứ khi nào người dùng:
- Cung cấp một đặc tả chức năng / business rule / user story / acceptance criteria và muốn có test case.
- Yêu cầu "viết test case", "tạo test plan", "phủ test cho màn/API/tính năng X".
- Dán một đoạn mô tả UI/luồng nghiệp vụ và hỏi cách kiểm thử.
- Muốn đẩy bộ test case đã có vào Lark Base.

KHÔNG cần dùng skill này nếu người dùng chỉ hỏi lý thuyết về khái niệm QA (không có spec cụ thể để sinh test case).

---

## Quy trình thực thi

### Bước 1 — Hiểu chức năng
Đọc kỹ spec: mục tiêu, actor/người dùng, luồng chính, luồng phụ, các trường dữ liệu, các nút/hành động, các trạng thái.

### Bước 2 — Bóc tách điểm kiểm thử
Với từng AC (Acceptance Criteria), từng BR (Business Rule), từng trường nhập liệu, từng luồng lỗi — xác định cái gì cần test.

Nếu spec không đánh số AC/BR rõ ràng, tự đánh số ngầm (AC-01, AC-02, BR-01...) để dùng cho trường `traceTo`, và ghi chú giả định này vào `assumptions`.

### Bước 3 — Áp dụng kỹ thuật thiết kế test
- **Equivalence Partitioning** — chia miền giá trị hợp lệ/không hợp lệ.
- **Boundary Value Analysis** — giá trị biên (min, max, min-1, max+1, rỗng, 0...).
- **Decision Table** — khi có nhiều điều kiện kết hợp ảnh hưởng đến kết quả.
- **State Transition** — khi đối tượng có nhiều trạng thái (draft/active, pending/approved...).
- **Error Guessing** — dựa kinh nghiệm để dự đoán lỗi thường gặp (double click, dữ liệu đặc biệt, race condition, ký tự đặc biệt/emoji, mất kết nối giữa luồng...).

### Bước 4 — Lập ma trận phủ
Đảm bảo MỖI AC và MỖI BR có ít nhất 1 test case trace tới nó qua trường `traceTo`. Trước khi xuất kết quả, tự rà lại: có AC/BR nào chưa được test case nào cover không?

### Bước 5 — Chấm độ ưu tiên theo rủi ro
`High` = ảnh hưởng luồng chính / dữ liệu / bảo mật / tiền. `Medium` = ảnh hưởng trải nghiệm nhưng có workaround. `Low` = UI nhỏ, edge case hiếm gặp.

### Bước 6 — Nếu thiếu thông tin quan trọng
Nếu spec thiếu dữ liệu cần để định nghĩa expected result cụ thể (ví dụ: giới hạn ký tự chưa nêu rõ), Claude tự tính toán một con số hợp lý dựa trên ngữ cảnh (độ rộng cột, chuẩn UI phổ biến...) và ghi rõ đây là **đề xuất cần xác nhận lại** trong `assumptions` — không để trống, không hỏi lại người dùng nếu có thể tự suy luận hợp lý.

---

## Nguyên tắc chất lượng (bắt buộc)

- **Atomic & Independent**: mỗi test case kiểm 1 điều, không phụ thuộc test case khác để hiểu.
- **Steps cụ thể, actionable**: viết như hướng dẫn thực thi, không mô tả mơ hồ.
- **Expected result đo được**: người thực thi có thể xác nhận PASS/FAIL rõ ràng, không chung chung ("hoạt động đúng").
- **Test data thực tế**: dùng giá trị cụ thể, không viết "dữ liệu hợp lệ" mà không có ví dụ.
- **Traceability**: mọi test case ghi rõ AC/BR nó kiểm qua `traceTo`.

## Độ phủ bắt buộc

Positive, Negative, Boundary, Business rule. Nếu spec có UI/UX → thêm loại `UI/UX`. Nếu spec có phân quyền/bảo mật/dữ liệu nhạy cảm → thêm loại `Security`. Nếu có hành vi bất thường/hiếm gặp đáng chú ý → thêm `Edge Case`.

---

## Schema output

Chỉ sinh **content fields**. KHÔNG sinh execution fields (status, actualResult, relatedBug, executedBy, executedDate) — hệ thống quản lý test case sẽ tự điền các trường này khi thực thi.

### Thứ tự field bắt buộc

```
id, module, name, type, priority, suite, automationCandidate, traceTo, preconditions, steps, testData, expectedResult
```

### Định nghĩa từng field

| Field | Kiểu | Bắt buộc | Mô tả |
|---|---|---|---|
| `id` | string | Có | Mã test case, format `TC-001`, `TC-002`... tăng dần, không trùng trong 1 lần sinh. |
| `module` | string | Có | Khu vực/luồng con của tính năng, ví dụ: "Đăng nhập - Nhập email", "Danh sách sản phẩm - Cột Trạng thái". |
| `name` | string | Có | Tên ngắn gọn, mô tả đúng việc test case kiểm tra. |
| `type` | enum | Có | Xem bảng enum bên dưới. |
| `priority` | enum | Có | High / Medium / Low. |
| `suite` | enum | Có | Smoke / Regression / New Feature / Exploratory. |
| `automationCandidate` | enum | Có | Yes / No — Yes nếu test case ổn định, có thể tự động hóa (không phụ thuộc UI hay đổi nhiều, không cần đánh giá chủ quan). |
| `traceTo` | string | Có | AC/BR mà test case này kiểm, ví dụ "AC-01" hoặc "AC-01, BR-02". Không để trống. |
| `preconditions` | string | Có | Điều kiện cần có trước khi thực thi test case. Nếu không có điều kiện đặc biệt, ghi "Không có". |
| `steps` | array[string] | Có | Danh sách bước thực hiện, mỗi bước 1 hành động cụ thể, actionable. |
| `testData` | string | Có (có thể rỗng nếu không áp dụng) | Dữ liệu test cụ thể dùng trong test case. Nếu không cần dữ liệu, ghi "Không áp dụng". |
| `expectedResult` | string | Có | Kết quả mong đợi, đo được/verify được rõ ràng. |

### Giá trị hợp lệ cho các field enum (phải khớp chính xác, case-sensitive)

- `type`: `Positive` \| `Negative` \| `Boundary` \| `Edge Case` \| `Security` \| `UI/UX`
- `priority`: `High` \| `Medium` \| `Low`
- `suite`: `Smoke` \| `Regression` \| `New Feature` \| `Exploratory`
- `automationCandidate`: `Yes` \| `No`

Không tự tạo giá trị ngoài danh sách trên. Nếu một test case có vẻ thuộc nhiều loại (ví dụ vừa Boundary vừa UI), chọn loại chính phù hợp nhất với mục đích kiểm thử của test case đó.

### Cấu trúc JSON đầy đủ

```json
{
  "summary": "Tóm tắt ngắn phạm vi đã phủ",
  "assumptions": ["Giả định 1", "Giả định 2 (nếu có số liệu tự đề xuất, ghi rõ ở đây và lý do)"],
  "openQuestions": ["Câu hỏi cần xác nhận lại với business/design nếu có"],
  "total": 0,
  "testCases": [
    {
      "id": "TC-001",
      "module": "Khu vực chức năng",
      "name": "Tên ngắn gọn",
      "type": "Positive",
      "priority": "High",
      "suite": "Regression",
      "automationCandidate": "Yes",
      "traceTo": "AC-01",
      "preconditions": "Điều kiện cần có",
      "steps": ["Bước 1...", "Bước 2..."],
      "testData": "Dữ liệu cụ thể",
      "expectedResult": "Kết quả mong đợi đo được"
    }
  ]
}
```

### Lưu ý khi export sang Lark Base

Trường `steps` là array trong JSON nhưng Lark Base field thường là kiểu Text (nhiều dòng) — khi push, script sẽ nối các bước bằng dấu xuống dòng và số thứ tự (`1. ... \n2. ...`). Nếu Lark Base table của bạn có field kiểu khác cho `steps`, cần chỉnh lại phần mapping trong script push.

---

## Định dạng output

- Trả kết quả trực tiếp dưới dạng 1 block JSON duy nhất trong thẻ ` ```json `, không thêm lời dẫn mở đầu/kết thúc bên ngoài block (trừ khi người dùng đang trò chuyện tương tác và cần giải thích thêm — trong trường hợp đó, phần giải thích để riêng ngoài block JSON).
- Ngôn ngữ của `steps`, `name`, `expectedResult`... theo ngôn ngữ mà người dùng dùng trong spec (mặc định tiếng Việt nếu spec tiếng Việt).
- KHÔNG dùng tool phân tích/code ngầm để tính toán khi không cần thiết — trả JSON trực tiếp từ tư duy nội bộ.

---

## Đẩy test case vào Lark Base

Khi người dùng yêu cầu đẩy bộ test case (đã sinh ở dạng JSON theo schema trên) vào Lark Base, dùng script `push_to_lark.py` dưới đây.

**Cấu hình cần có** (truyền qua biến môi trường hoặc argument):

| Biến | Lấy từ đâu |
|---|---|
| `LARK_APP_ID` | Lark Developer Console > App ID |
| `LARK_APP_SECRET` | Lark Developer Console > App Secret |
| `LARK_APP_TOKEN` | URL của Base: `.../base/<APP_TOKEN>?table=...` |
| `LARK_TABLE_ID` | URL của Base: `...?table=<TABLE_ID>` |

App phải được thêm quyền `bitable:app` và được add làm collaborator của Base (Base > Share > thêm app theo App ID).

**Cách chạy:**

```bash
export LARK_APP_ID=cli_xxx
export LARK_APP_SECRET=xxx
export LARK_APP_TOKEN=xxx
export LARK_TABLE_ID=tblxxx
python push_to_lark.py --input test_cases.json
```

**Trước khi chạy**, xác nhận với người dùng:
- Bảng Lark Base đích có đúng các cột không (tên phải khớp chính xác).
- Các field single-select (`type`, `priority`, `suite`, `automationCandidate`) có đúng option values như enum ở trên không — nếu không, Lark API sẽ trả lỗi hoặc tạo option mới ngoài ý muốn.

> **Lưu ý domain**: Script dùng `open.larksuite.com` (Lark quốc tế). Nếu dùng Feishu/Lark Trung Quốc, đổi `BASE_URL` thành `open.feishu.cn`.

### Script: push_to_lark.py

```python
"""
push_to_lark.py — Đẩy bộ test case (JSON theo schema của skill test-case-generator)
vào một bảng Lark Base (Bitable) thông qua Lark Open API.

KHÔNG hardcode credentials vào file này hoặc vào bất kỳ nơi nào commit lên git.
Truyền qua biến môi trường hoặc argument dòng lệnh.
"""

import argparse
import json
import os
import sys
import time
import urllib.request
import urllib.error

BASE_URL = "https://open.larksuite.com"


def get_tenant_access_token(app_id: str, app_secret: str) -> str:
    url = f"{BASE_URL}/open-apis/auth/v3/tenant_access_token/internal"
    payload = json.dumps({"app_id": app_id, "app_secret": app_secret}).encode("utf-8")
    req = urllib.request.Request(
        url, data=payload, headers={"Content-Type": "application/json; charset=utf-8"}
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        data = json.loads(resp.read().decode("utf-8"))
    if data.get("code") != 0:
        raise RuntimeError(f"Không lấy được tenant_access_token: {data}")
    return data["tenant_access_token"]


def test_case_to_fields(tc: dict) -> dict:
    """Map 1 test case (theo schema của skill) sang field Lark Base.

    QUAN TRỌNG: tên field bên dưới (bên trái) phải khớp CHÍNH XÁC với tên
    cột đã tạo trên Lark Base của bạn. Nếu bảng dùng tên cột khác
    (ví dụ tiếng Việt có dấu), hãy sửa lại key bên trái cho khớp trước khi chạy.
    """
    steps = tc.get("steps", [])
    steps_text = "\n".join(f"{i+1}. {s}" for i, s in enumerate(steps))

    return {
        "ID": tc.get("id", ""),
        "Module": tc.get("module", ""),
        "Name": tc.get("name", ""),
        "Type": tc.get("type", ""),
        "Priority": tc.get("priority", ""),
        "Suite": tc.get("suite", ""),
        "AutomationCandidate": tc.get("automationCandidate", ""),
        "TraceTo": tc.get("traceTo", ""),
        "Preconditions": tc.get("preconditions", ""),
        "Steps": steps_text,
        "TestData": tc.get("testData", ""),
        "ExpectedResult": tc.get("expectedResult", ""),
    }


def batch_create_records(token: str, app_token: str, table_id: str, records: list, chunk_size: int = 100):
    url = f"{BASE_URL}/open-apis/bitable/v1/apps/{app_token}/tables/{table_id}/records/batch_create"
    headers = {
        "Content-Type": "application/json; charset=utf-8",
        "Authorization": f"Bearer {token}",
    }

    created = 0
    for i in range(0, len(records), chunk_size):
        chunk = records[i : i + chunk_size]
        payload = json.dumps({"records": [{"fields": f} for f in chunk]}).encode("utf-8")
        req = urllib.request.Request(url, data=payload, headers=headers, method="POST")
        try:
            with urllib.request.urlopen(req, timeout=20) as resp:
                data = json.loads(resp.read().decode("utf-8"))
        except urllib.error.HTTPError as e:
            body = e.read().decode("utf-8")
            raise RuntimeError(f"HTTP {e.code} khi tạo record: {body}")

        if data.get("code") != 0:
            raise RuntimeError(f"Lark API trả lỗi: {data}")

        created += len(chunk)
        print(f"  -> Đã đẩy {created}/{len(records)} test case...")
        time.sleep(0.3)  # tránh rate limit

    return created


def main():
    parser = argparse.ArgumentParser(description="Đẩy test case JSON vào Lark Base")
    parser.add_argument("--input", required=True, help="Đường dẫn file JSON test case (theo schema skill)")
    parser.add_argument("--app-id", default=os.environ.get("LARK_APP_ID"))
    parser.add_argument("--app-secret", default=os.environ.get("LARK_APP_SECRET"))
    parser.add_argument("--app-token", default=os.environ.get("LARK_APP_TOKEN"))
    parser.add_argument("--table-id", default=os.environ.get("LARK_TABLE_ID"))
    args = parser.parse_args()

    missing = [
        name
        for name, val in [
            ("app-id/LARK_APP_ID", args.app_id),
            ("app-secret/LARK_APP_SECRET", args.app_secret),
            ("app-token/LARK_APP_TOKEN", args.app_token),
            ("table-id/LARK_TABLE_ID", args.table_id),
        ]
        if not val
    ]
    if missing:
        print(f"Thiếu cấu hình: {', '.join(missing)}. Xem hướng dẫn ở đầu file script.", file=sys.stderr)
        sys.exit(1)

    with open(args.input, "r", encoding="utf-8") as f:
        data = json.load(f)

    test_cases = data.get("testCases", data if isinstance(data, list) else [])
    if not test_cases:
        print("Không tìm thấy test case nào trong file input.", file=sys.stderr)
        sys.exit(1)

    print("Đang lấy access token...")
    token = get_tenant_access_token(args.app_id, args.app_secret)

    records = [test_case_to_fields(tc) for tc in test_cases]
    print(f"Chuẩn bị đẩy {len(records)} test case vào Lark Base (table_id={args.table_id})...")
    created = batch_create_records(token, args.app_token, args.table_id, records)

    print(f"Hoàn tất: đã tạo {created} record trên Lark Base.")


if __name__ == "__main__":
    main()
```
