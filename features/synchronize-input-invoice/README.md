# Tên chức năng: Đồng bộ hóa đơn đầu vào
## Mô tả
Chức năng cho phép người dùng đồng bộ hóa đơn đầu vào qua Cơ quan thuế.
Người dùng sẽ nhập Form bao gồm các trường: Tên đăng nhập, Mật khẩu, Email nhận thông báo, Ngày bắt đầu đồng bộ, Tình trạng kết nối sau đó ấn Lưu.
Ngoài nút Lưu ra còn 2 nút Quay lại và Kết nối

Tài liệu nghiệp vụ BA trong file html thì bắt đầu từ phần Mô tả màn hình tới hết phần luồng xử lý. Lưu ý rằng trên giao diện html hai phần này sẽ được mô tả dưới dạng bảng 

File json API thì sẽ có thừa rất nhiều API khác, nhưng bạn hãy chỉ sử dụng các API cần dùng tôi liệt kê ở dưới thôi
## Tài liệu
- `docs/ba-dong-bo-hoa-don.html` - Tài liệu nghiệp vụ BA, mô tả luồng xử lý
- `docs/api-docs.json` - Đặc tả API backend (endpoints, request/response)

## API cần dùng
Chỉ sử dụng các API sau từ file swagger:
- `POST /v6/input-invoice-tax-sync-config` - Thực hiện đồng bộ hóa đơn đầu vào qua CQT
