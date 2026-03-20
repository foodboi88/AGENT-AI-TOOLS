---
description: Hướng dẫn sử dụng Antigravity AI để gen code trong dự án VNPAY Invoice
---

# Hướng dẫn sử dụng AI Agent (Antigravity) trong VNPAY Invoice

## Tổng quan hệ thống AI Agent

Dự án đã được cấu hình sẵn 3 thành phần:

1. **Rules** (`.agent/rules/`) – Quy tắc coding standards
2. **Skills** (`.agent/skills/`) – Kỹ năng sinh code
3. **Workflows** (`.agent/workflows/`) – Quy trình làm việc

---

## Cách sử dụng: Gen toàn bộ một chức năng

### Bước 1 – Chuẩn bị tài liệu

Trước khi yêu cầu AI gen code, chuẩn bị đủ 2 nguồn:

**A. Tài liệu BA** – mô tả nghiệp vụ, bao gồm:

- Tên chức năng (tiếng Việt + tiếng Anh)
- Mô tả màn hình: List, Create, Edit, Detail, Filter, Modal...
- Trường dữ liệu: tên field, kiểu dữ liệu (text, number, date, select...)
- Validation rules: bắt buộc, max length, format...
- Luồng xử lý: xem → sửa, có xác nhận khi xóa, redirect sau tạo...

**B. Mô tả API từ BE** – bao gồm:

```
GET    /api/{endpoint}              – Lấy danh sách (có phân trang)
POST   /api/{endpoint}              – Tạo mới
PUT    /api/{endpoint}/{id}         – Cập nhật
DELETE /api/{endpoint}/{id}         – Xóa
GET    /api/{endpoint}/{id}         – Chi tiết

Request params/body: { field1: type, field2: type, ... }
Response: { code: 0, data: { data: [...], total: number }, message: "" }
```

### Bước 2 – Yêu cầu AI gen code

Dùng slash command `/generate-feature` và dán tài liệu:

```
/generate-feature

**Tên chức năng**: [Tên tiếng Việt]

**Tài liệu BA**:
[Dán mô tả BA vào đây]

**Mô tả API**:
[Dán mô tả API vào đây]
```

### Bước 3 – Xác nhận kế hoạch

AI sẽ trình bày kế hoạch (files sẽ tạo, tên classes, routing...).
**Xem xét và xác nhận** trước khi AI bắt đầu viết code.

### Bước 4 – AI gen code

AI sẽ sinh lần lượt: Interface → Service → Chạy lệnh tạo lib -> Chạy lệnh component (Component, Html)

### Bước 5 – Việc cần làm thủ công sau khi AI gen

AI sẽ báo cáo các việc bạn cần tự làm:

- Thêm endpoint vào `WCEnpoints` enum (`libs/enums/...`)
- Đăng ký lazy route trong app routing
- Thêm menu item nếu cần (`in-login.component.ts`)
- Export interface mới từ `libs/interfaces/src/index.ts`

---

## Các yêu cầu code tự động được áp dụng

AI sẽ **tự động** áp dụng các quy tắc sau (không cần nhắc):

- ✅ `ChangeDetectionStrategy.OnPush` cho mọi component
- ✅ `private destroy$ = new Subject<void>()` + `ngOnDestroy` cleanup
- ✅ `takeUntil(this.destroy$)` cho mọi subscription
- ✅ Service chỉ return Observable, không subscribe
- ✅ Import alias `@invoice-mass/...` thay vì relative path
- ✅ `TranslateModule.forChild()` trong feature module
- ✅ Xử lý cả `next` và `error` trong subscribe
- ✅ Dùng `NotificationService` để hiển thị lỗi/thành công

---

## Ví dụ format mô tả API

```
ENDPOINT: /wc/customer
METHOD: GET (list), POST (create), PUT (update/:id), DELETE (delete/:id)

Params (GET list):
- pageNumber: number (default 0)
- pageSize: number (default 10)
- name: string (optional, tên khách hàng)
- taxCode: string (optional, mã số thuế)
- fromDate: string (optional, format yyyy-MM-dd)
- toDate: string (optional, format yyyy-MM-dd)

Response (GET list):
{
  code: 0,
  message: "Success",
  data: {
    data: [
      {
        id: 1,
        stringId: "abc-123",
        name: "Công ty ABC",
        taxCode: "0123456789",
        address: "Hà Nội",
        email: "abc@gmail.com",
        phone: "0987654321",
        status: 1,
        createdDate: "2024-01-01T00:00:00"
      }
    ],
    total: 100
  }
}

Request body (POST create):
{
  name: string (required, max 255),
  taxCode: string (optional, max 14),
  address: string (optional, max 500),
  email: string (optional, format email),
  phone: string (optional, max 20)
}

Response (POST create):
{ code: 0, message: "Tạo thành công", data: null }
```
