---
name: gen-doc
description: |
  Hướng dẫn đọc và trích xuất nội dung nghiệp vụ từ file HTML (Confluence/Wiki).
  File HTML thường rất lớn, chứa nhiều noise (CSS, scripts, navigation).
  Skill này chỉ ra cách tìm và trích xuất phần nội dung có giá trị.
---

# Skill: Read HTML Doc – Đọc tài liệu BA từ file HTML Confluence

## Vấn đề

File HTML được save từ Confluence/Wiki nội bộ thường rất nặng (500KB–1MB+), chứa:
- ~90% là noise: CSS themes (hàng nghìn dòng CSS variables), JavaScript, editor toolbar, navigation sidebar, metadata
- ~10% là nội dung nghiệp vụ thực sự: bảng mô tả màn hình, luồng xử lý, danh sách lỗi

**LƯU Ý QUAN TRỌNG:**
- KHÔNG thể dùng `grep` tìm text tiếng Việt trong file HTML này (text bị encode dưới dạng UTF-8 entities)
- KHÔNG thể dùng `grep` tìm HTML tags (`<table`, `<th`) vì chúng nằm trong content dày đặc
- KHÔNG thể dùng browser subagent để mở file local (bị chặn `file:///`)
- **PHẢI dùng script Node.js** để extract text content ra file riêng trước khi đọc

## Quy trình thực hiện

### Bước 1: Đọc README.md trước

Luôn đọc `README.md` trong folder feature TRƯỚC khi đọc HTML:
```
.agent/features/{feature-name}/README.md
```

README cho biết:
- File HTML nào cần đọc
- Phần nào trong HTML chứa nội dung cần thiết
- Những API nào liên quan

### Bước 2: Chạy script extract nội dung từ HTML

Tạo file script Node.js tạm thời tại cùng folder với file HTML, rồi chạy:

```javascript
// File: .agent/features/{feature-name}/docs/extract.js
const fs = require('fs');

// === CẤU HÌNH: Thay đổi đường dẫn cho phù hợp ===
const INPUT = 'f:/vnpay-project/invoice-v6/.agent/features/{feature-name}/docs/{ten-file}.html';
const OUTPUT = 'f:/vnpay-project/invoice-v6/.agent/features/{feature-name}/docs/ba-extracted.txt';

const html = fs.readFileSync(INPUT, 'utf8');

// Bước 2a: Loại bỏ hoàn toàn <style> và <script> (chiếm ~90% file)
let c = html
  .replace(/<style[^>]*>[\s\S]*?<\/style>/gi, '')
  .replace(/<script[^>]*>[\s\S]*?<\/script>/gi, '');

// Bước 2b: Decode HTML entities
c = c
  .replace(/&nbsp;/g, ' ')
  .replace(/&amp;/g, '&')
  .replace(/&lt;/g, '<')
  .replace(/&gt;/g, '>')
  .replace(/&#39;/g, "'")
  .replace(/&quot;/g, '"');

// Bước 2c: Giữ lại cấu trúc bảng (quan trọng - BA dùng bảng)
c = c.replace(/<\/tr>/gi, '\n---ROW---\n');
c = c.replace(/<\/td>/gi, ' | ');
c = c.replace(/<\/th>/gi, ' | ');

// Bước 2d: Giữ lại cấu trúc văn bản
c = c.replace(/<br\s*\/?>/gi, '\n');
c = c.replace(/<\/p>/gi, '\n');
c = c.replace(/<\/h[1-6]>/gi, '\n');
c = c.replace(/<\/li>/gi, '\n');

// Bước 2e: Xóa tất cả HTML tags còn lại
c = c.replace(/<[^>]+>/g, '');

// Bước 2f: Dọn dẹp khoảng trắng
c = c.replace(/[ \t]+/g, ' ');
c = c.replace(/\n\s*\n/g, '\n');

// Bước 2g: Lọc dòng trống và quá ngắn
const lines = c.split('\n')
  .map(l => l.trim())
  .filter(l => l.length > 2);

// Ghi file output
fs.writeFileSync(OUTPUT, lines.join('\n'), 'utf8');
console.log('Done! Lines extracted: ' + lines.length);
console.log('\n--- Content preview ---\n');
console.log(lines.join('\n'));
```

Chạy script:
```bash
node f:/vnpay-project/invoice-v6/.agent/features/{feature-name}/docs/extract.js
```

**Kết quả**: File `ba-extracted.txt` chứa text thuần với cấu trúc:
- Dòng `---ROW---` = phân cách các hàng trong bảng
- Ký tự `|` = phân cách các cột trong bảng
- Text thuần = nội dung nghiệp vụ

### Bước 3: Đọc file extracted và xác định vùng nội dung chính

Đọc file `ba-extracted.txt` bằng `view_file`. Nội dung nghiệp vụ nằm từ phần **"Mô tả màn hình"** (hoặc **"Đặc tả nghiệp vụ"**) tới trước dòng **"Write a comment..."** hoặc **"LikeBe the first to like this"**.

Bỏ qua các phần đầu file (navigation, sidebar, menu) và cuối file (editor toolbar, confluence UI).

Cấu trúc tài liệu BA thường gồm:
- **Đặc tả nghiệp vụ**: Mô tả yêu cầu, điều kiện trước, kết quả mong muốn, tác nhân
- **Mô tả màn hình**: Bảng liệt kê các trường với cột: STT, Hạng mục, Kiểu hiển thị, Kiểu thao tác, Bắt buộc, Độ dài, Mô tả
- **Nút chức năng**: Bảng liệt kê các button
- **Luồng xử lý**: Bảng mô tả từng bước với cột: Thao tác, Tác nhân (Web Client / BE Server / bên thứ 3), Mô tả
- **Danh sách lỗi**: Bảng lồng trong luồng xử lý với cột: Trường hợp, Nội dung thông báo

### Bước 4: Lưu ý tập trung vào phần của Frontend thôi:
Các phần có tác nhân liên quan đến BE, DB, hoặc của 1 bên thứ 3 thì vẫn đưa vào tài liệu, nhưng nếu có vấn đề không đồng nhất hay mâu thuẫn thì ưu tiên theo tài liệu BA, không cần hỏi lại developer.


### Bước 5: Cấu trúc hóa thành file Markdown

Tạo file `.md` cùng tên với file HTML gốc. Tổ chức nội dung:

```markdown
# {Tên chức năng}

## 1/ Đặc tả nghiệp vụ

| Hạng mục | Mô tả |
|----------|-------|
| **Mô tả yêu cầu** | ... |
| **Điều kiện trước** | ... |
| **Kết quả mong muốn** | ... |
| **Tác nhân** | ... |

## 3/ Mô tả màn hình

### Trường thông tin

| STT | Hạng mục | Kiểu hiển thị | Kiểu thao tác | Bắt buộc | Độ dài | Mô tả |
|-----|----------|---------------|----------------|----------|--------|-------|
| 1   | ...      | Textbox       | Text           | Có       | 50     | ...   |

### Nút chức năng

| STT | Hạng mục | Kiểu hiển thị | Kiểu thao tác | Mô tả |
|-----|----------|---------------|----------------|-------|
| 1   | Lưu      | Button        | Click          | ...   |

## 4/ Luồng xử lý

### Luồng 1: {Tên luồng}

| Bước | Thao tác | Tác nhân | Mô tả |
|------|----------|----------|-------|
| 1    | ...      | Web Client | ... |

**Danh sách lỗi:**

| # | Trường hợp | Nội dung thông báo |
|---|-----------|-------------------|
| 1 | ...       | ...               |
```

### Bước 5: Kiểm tra tính đúng đắn và đồng nhất

Đọc lại toàn bộ file markdown đã tạo, tìm:

1. **Tên trường không đồng nhất**: Ví dụ mô tả màn hình ghi "đơn vị quản lý" nhưng luồng xử lý ghi "đơn vị sử dụng"
2. **Thuật ngữ mâu thuẫn**: Ví dụ tiêu đề ghi "CQT" nhưng nội dung ghi "TCT"
3. **Logic không rõ ràng**: Ví dụ validate Email ở bước "Kết nối" nhưng Email không phải dữ liệu gửi lên hệ thống ngoài
4. **Thông tin thiếu**: Ví dụ không có API GET để lấy dữ liệu cấu hình hiện tại

Nếu phát hiện bất kỳ điểm nào ở trên → **List ra và hỏi developer** trước khi gen code.

### Bước 6: Dọn dẹp file tạm

Sau khi đã tạo xong file `.md`, xóa các file tạm:
- `extract.js` (script)
- `ba-extracted.txt` (text thô)

Chỉ giữ lại:
- File `.html` gốc (để tham chiếu khi cần)
- File `.md` đã cấu trúc (dùng cho các skill gen code)