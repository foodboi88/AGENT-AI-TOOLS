---
description: Generate nội dung file i18n (en.json, vi.json) và cập nhật HTML với translate pipe
---

# Workflow – Generate i18n cho một chức năng Angular

Workflow này hướng dẫn từng bước để tạo file i18n, extract text tiếng Việt trong HTML, bổ sung key vào JSON, và thay thế text thuần bằng `translate` pipe trong HTML.

---

## Bước 1 – Hỏi đường dẫn file HTML

Hỏi người dùng:

```
Bạn muốn tạo i18n cho chức năng nào? Hãy cung cấp đường dẫn đầy đủ tới file HTML cần xử lý.
```

*Ví dụ:*
`f:\vnpay-project\invoice-v6\libs\pages\web-client\system\config\synchronize-input-invoice\src\lib\synchronize-input-invoice\synchronize-input-invoice.component.html`

Ghi nhớ đường dẫn này để dùng trong các bước tiếp theo. Từ đường dẫn đó, xác định **tên chức năng** (feature name) dùng làm tên top-level key trong JSON, ví dụ: `synchronize_input_invoice`.

---

## Bước 2 – Hỏi về thư mục i18n của chức năng

Hỏi người dùng:

```
Bạn đã tạo thư mục i18n riêng cho chức năng này chưa?
- Nếu **đã có**: hãy cung cấp đường dẫn thư mục đó.
- Nếu **chưa có**: trả lời "chưa", hệ thống sẽ tạo tự động.
```

**Nếu người dùng chưa có thư mục i18n**, sử dụng tool `write_to_file` để tạo 2 file sau:

- `f:\vnpay-project\invoice-v6\apps\libs\assets\src\lib\i18n\<ten_chuc_nang>\en.json`
- `f:\vnpay-project\invoice-v6\apps\libs\assets\src\lib\i18n\<ten_chuc_nang>\vi.json`

Nội dung khởi tạo của mỗi file:

```json
{
  "<ten_chuc_nang>": {}
}
```

**Nếu người dùng đã có**, ghi nhớ đường dẫn được cung cấp rồi tiếp tục bước 3.

---

## Bước 3 – Đọc và phân tích file HTML

Dùng tool `view_file` để đọc toàn bộ nội dung file HTML.

Sau khi đọc xong, tiến hành **phân tích và liệt kê 2 nhóm**:

### Nhóm A – Text tiếng Việt thuần (chưa dùng translate pipe)

Những đoạn text nằm trực tiếp trong template như:
```html
<span>Trạng thái kết nối</span>
<label>Nhập hóa đơn</label>
Trạng thái:
```

Với mỗi đoạn text, đề xuất key theo chuẩn `snake_case` không dấu.

### Nhóm B – Key dạng `snake_case` đã dùng trong HTML nhưng **chưa có trong file i18n**

Ví dụ HTML đã có: `{{ 'tinh_trang_ket_noi' | translate }}` nhưng file JSON chưa có key `tinh_trang_ket_noi`.

---

## Bước 4 – Xác nhận danh sách với người dùng

Hiển thị toàn bộ danh sách key sẽ thêm theo dạng bảng:

| Key (snake_case)              | Nội dung VI                    | Nội dung EN (dịch tạm)      |
|-------------------------------|--------------------------------|-----------------------------|
| tinh_trang_ket_noi            | Trạng thái kết nối             | Connection status           |
| nhap_hoa_don                  | Nhập hóa đơn                   | Input invoice               |
| ...                           | ...                            | ...                         |

Hỏi người dùng:
```
Danh sách key trên có đúng không? Bạn muốn chỉnh sửa gì không trước khi ghi vào file?
```

Chờ xác nhận trước khi thực hiện bước 5 và 6.

---

## Bước 5 – Cập nhật file `vi.json` và `en.json`

Dùng tool `view_file` để đọc nội dung hiện tại của 2 file JSON.

Sau đó dùng `multi_replace_file_content` để **bổ sung** các key mới vào đúng object `<ten_chuc_nang>`, **không xóa** các key cũ.

**Cấu trúc JSON chuẩn** (chỉ 2 cấp, không lồng sâu thêm):

`vi.json`:
```json
{
  "synchronize_input_invoice": {
    "tinh_trang_ket_noi": "Trạng thái kết nối",
    "nhap_hoa_don": "Nhập hóa đơn",
    "luu": "Lưu",
    "huy": "Hủy"
  }
}
```

`en.json`:
```json
{
  "synchronize_input_invoice": {
    "tinh_trang_ket_noi": "Connection status",
    "nhap_hoa_don": "Input invoice",
    "luu": "Save",
    "huy": "Cancel"
  }
}
```

> ⚠️ Lưu ý: Key trong HTML sẽ có dạng `'synchronize_input_invoice.tinh_trang_ket_noi'` khi dùng với cấu trúc nested như trên. Nếu muốn dùng key phẳng không có dấu chấm, hãy đặt tất cả key ở cấp gốc (tùy theo cách cấu hình `TranslateLoader` của dự án). **Hỏi người dùng để xác nhận** cách đang dùng trong dự án trước khi quyết định dùng nested hay flat.

---

## Bước 6 – Cập nhật file HTML

Dùng `multi_replace_file_content` để thay thế từng đoạn text thuần bằng translate pipe:

**Trước:**
```html
<span>Trạng thái kết nối</span>
```

**Sau (nested key):**
```html
<span>{{ 'synchronize_input_invoice.tinh_trang_ket_noi' | translate }}</span>
```

**Hoặc (flat key – nếu dự án dùng flat):**
```html
<span>{{ 'tinh_trang_ket_noi' | translate }}</span>
```

> Thực hiện tất cả thay thế trong **một lần gọi** `multi_replace_file_content` để tránh conflict.

---

## Bước 7 – Kiểm tra lại kết quả

1. Dùng `view_file` để đọc lại file HTML và 2 file JSON.
2. Xác nhận:
   - Không còn text tiếng Việt thuần trong HTML (ngoại trừ placeholder, title attribute nếu chưa xử lý).
   - Tất cả key trong HTML đều có đủ trong `vi.json` và `en.json`.
3. Thông báo kết quả cho người dùng.

---

## 📌 Lưu ý quan trọng cho assistant

- **Không tự ý đổi tên key** – nếu key đã tồn tại trong HTML (dạng `'ten_key' | translate`), giữ nguyên tên đó.
- **Không xóa key cũ** trong file JSON, chỉ bổ sung key mới.
- **Hỏi xác nhận** sau bước 4 trước khi ghi file.
- **Xác định feature name** từ đường dẫn file HTML (thường là tên folder component).
- **Hỏi về cấu trúc key** (nested vs flat) nếu chưa rõ cách dự án đang load i18n.
- Tất cả đường dẫn phải là **đường dẫn tuyệt đối**.
