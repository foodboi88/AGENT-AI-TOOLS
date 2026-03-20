---
description: Tạo toàn bộ code cho một chức năng Angular từ tài liệu BA và mô tả API
---

# Workflow: Sinh chức năng đầy đủ từ BA + API

## Điều kiện tiên quyết

USER phải đã chuẩn bị folder tài liệu tại `.agent/features/<tên-chức-năng>/` với:
- `README.md` – mô tả tổng quan, liệt kê API cần dùng
- `docs/` – chứa file BA (.html/.md) và API spec (.json/.md)

## 1. Các bước thực hiện sẽ như sau

### 1.1 Purifying file html ra file md
Sử dụng skill gen-doc-md để tạo ra file tài liệu dạng markdown
Nếu trong quá trình tạo có vướng mắc hay lấn cấn trong tài liệu hãy hỏi developer

### 1.2 Đọc tài liệu đầu vào
Sau khi đã có file md thì hãy đọc kỹ file này để nắm được nghiệp vụ chức năng nhé
Kèm theo đó là hãy xem qua ảnh giao diện chức năng ở folder screenshots để nắm được cơ bản giao diện (nếu có a)

### 1.3. Sinh interface

### 1.4. Sinh service

### 1.5. Yêu cầu người dùng tạo component rỗng

### 1.6. Yêu cầu người dùng cấu hình route + menu sidebar

### 1.7. Sinh form

### 1.8. Dựng file html

## 2. Trình bày kế hoạch

Trích xuất từ tài liệu và trình bày cho USER xác nhận:

- Tên chức năng (tiếng Việt + English cho tên file)
- Danh sách màn hình sẽ sinh (List, Create, Edit, Detail, Modal...)
- Danh sách fields + kiểu dữ liệu + validation
- Danh sách files sẽ tạo/sửa (với đường dẫn cụ thể)

**DỪNG LẠI** chờ USER xác nhận trước khi viết code.

## 3. Sinh code theo Skill
### 1.1 Purifying file html ra file md
Sử dụng skill gen-doc-md để tạo ra file tài liệu dạng markdown
Nếu trong quá trình tạo có vướng mắc hay lấn cấn trong tài liệu hãy hỏi developer

### 1.2 Đọc tài liệu đầu vào
Sau khi đã có file md thì hãy đọc kỹ file này để nắm được nghiệp vụ chức năng nhé
Kèm theo đó là hãy xem qua ảnh giao diện chức năng ở folder screenshots để nắm được cơ bản giao diện (nếu có a)

### 1.3. Sinh interface

### 1.4. Sinh service

### 1.5. Yêu cầu người dùng tạo component rỗng

### 1.6. Yêu cầu người dùng cấu hình route + menu sidebar

### 1.7. Sinh form

### 1.8. Dựng file html

## 4. Báo cáo kết quả

Sau khi sinh xong, liệt kê:

- ✅ Danh sách files đã tạo (với đường dẫn đầy đủ)
- ⚠️ Các việc USER cần làm thủ công:
  - Thêm endpoint vào `WCEnpoints` enum nếu chưa có
  - Thêm lazy route vào app routing module
  - Thêm menu item nếu cần
  - Export interface mới từ `libs/interfaces/src/index.ts`
- ❓ Những điểm chưa rõ trong tài liệu BA cần hỏi thêm