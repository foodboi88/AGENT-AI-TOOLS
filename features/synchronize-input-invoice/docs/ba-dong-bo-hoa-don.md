# 2.7.11. Đồng bộ hóa đơn đầu vào qua CQT

> **Ghi chú làm rõ từ developer:**
> - CQT và TCT là **cùng một đơn vị** → thống nhất dùng **CQT** trong toàn bộ tài liệu
> - Trường "Link website CQT" → **fix cứng trong code** (ReadOnly, không lấy từ API)
> - Email **được validate và gửi lên backend** ở cả bước "Kết nối" lẫn "Lưu"
> - API `POST /v6/input-invoice-tax-sync-config` chỉ dùng cho **nút "Lưu"**. API cho nút "Kết nối" **chưa có từ BE**
> - Lưu thành công → **navigate về trang chủ**

## 1/ Đặc tả nghiệp vụ

| Hạng mục | Mô tả |
|----------|-------|
| **Mô tả yêu cầu** | Cấu hình tham số liên quan tới luồng đồng bộ hóa đơn bằng tài khoản đăng nhập Portal CQT |
| **Điều kiện trước** | User đăng nhập hệ thống thành công. Có phân quyền chức năng |
| **Kết quả mong muốn** | Thiết lập tham số theo yêu cầu thành công. Hệ thống cài đặt job chạy theo tham số đã cấu hình |
| **Tác nhân** | User, Web Client, BE Server, Portal CQT |

## 3/ Mô tả màn hình (MH1)

### Trường thông tin

| STT | Hạng mục | Kiểu hiển thị | Kiểu thao tác | Bắt buộc | Độ dài | Mô tả |
|-----|----------|---------------|----------------|----------|--------|-------|
| 1 | Link website CQT | Textbox | ReadOnly | -- | -- | Hiển thị link trang web Cổng thông tin điện tử của Cơ quan thuế. **Fix cứng trong code**. Disable, chỉ cho phép người dùng xem dữ liệu |
| 2 | Tên đăng nhập | Textbox | Text | Có | 19 | Cho phép nhập tối đa 19 ký tự, cho phép nhập tất cả các ký tự. Disable nếu xử lý "Kết nối" với hệ thống CQT thành công. *Note: Cấu hình lần đầu → mặc định trống. Cấu hình lần sau → mặc định theo giá trị cấu hình thành công trước đó* |
| 3 | Mật khẩu | Textbox | Text | Có | 15 | Cho phép nhập Mật khẩu đăng nhập website CQT. Quy tắc: Mật khẩu hợp lệ thuộc khoảng [8-15] ký tự, phải bao gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt. Thực hiện mã hóa thành dấu `***`. Click icon Ẩn/Hiện mật khẩu để xem tường minh/mask. Disable nếu "Kết nối" thành công. *Note: Cấu hình lần đầu → mặc định trống. Cấu hình lần sau → mặc định theo giá trị trước đó* |
| 4 | Email nhận thông báo | Textbox | Text | Có | 50 | Cho phép nhập email nhận thông báo từ hệ thống Invoice. Cho phép nhập số, chữ, ký tự đặc biệt, viết liền không dấu. Định dạng: `text@text.text` hoặc `text@text.text.text`. *Note: Cấu hình lần đầu → mặc định trống. Cấu hình lần sau → mặc định theo giá trị trước đó* |
| 5 | Ngày bắt đầu đồng bộ | Datetime picker | Select | Có | -- | Định dạng: `dd/mm/yyyy`. Mặc định: T+1 (T là ngày hiện tại). Cho phép chọn để thay đổi, ngày bắt đầu đồng bộ phải >= T+1. Disable giá trị từ ngày hiện tại trở về quá khứ. *Note: Cấu hình lần đầu → mặc định T+1. Cấu hình lần sau → mặc định theo giá trị trước đó* |
| 6 | Tình trạng kết nối | Icon | Click | -- | -- | Cho phép click để ON/OFF kết nối với CQT. ON: Hệ thống chạy job đồng bộ hóa đơn từ TCT. OFF: Hệ thống không chạy job. Lần đầu khai báo → mặc định OFF, tự động ON nếu nhấn "Kết nối" thành công |

### Nút chức năng

| STT | Hạng mục | Kiểu hiển thị | Kiểu thao tác | Mô tả |
|-----|----------|---------------|----------------|-------|
| 1 | Quay lại | Button | Click | Luôn hiển thị. Click → Quay lại màn hình trước đó |
| 2 | Kết nối | Button | Click | Luôn hiển thị. Nhấn kết nối thành công → Disable button. Tham chiếu logic xử lý |
| 3 | Lưu | Button | Click | Hiển thị sau khi nhấn "Kết nối" thành công. Tham chiếu logic xử lý |

## 4/ Luồng xử lý

### Luồng 1: Truy cập màn hình chức năng

| Bước | Thao tác | Tác nhân | Mô tả |
|------|----------|----------|-------|
| 1 | Truy cập chức năng | Web Client | Từ trang chủ → Vào menu chức năng, chọn "Hệ thống" → Chọn "Cấu hình tham số" → Chọn "Đồng bộ hóa đơn đầu vào qua CQT". Kiểm tra quyền truy cập: **Không hợp lệ** → Hiển thị lỗi. **Hợp lệ** → Hiển thị màn hình |

**Danh sách lỗi (truy cập):**

| # | Trường hợp | Nội dung thông báo |
|---|-----------|-------------------|
| 1 | User không có quyền xem/xuất dữ liệu | Tài khoản không có quyền truy cập chức năng |

### Luồng 2: Người dùng nhấn nút "Kết nối"

| Bước | Thao tác | Tác nhân | Mô tả |
|------|----------|----------|-------|
| 1 | Nhập thông tin và nhấn "Kết nối" | Web Client | Kiểm tra validate dữ liệu. **Không hợp lệ** → Hiển thị lỗi. **Hợp lệ** → Gửi yêu cầu kết nối xuống BE Server |
| 2 | Gửi kết nối sang CQT | BE Server | Nhận yêu cầu và gửi thông tin kết nối sang CQT gồm: Link website CQT, Tên đăng nhập, Mật khẩu |
| 3 | Kiểm tra đăng nhập | Portal CQT | Kiểm tra thông tin Tài khoản đăng nhập, Mật khẩu. Trả kết quả cho BE Server |
| 4 | Trả kết quả | BE Server | Trả kết quả cho Web Client |
| 5 | Hiển thị kết quả | Web Client | **Không thành công** → Hiển thị lỗi. **Thành công** → Thông báo "Kết nối đến hệ thống CQT thành công". Disable button "Kết nối", Enable button "Lưu". Disable trường "Tên đăng nhập" và "Mật khẩu" |

**Danh sách lỗi (validate kết nối):**

| # | Trường hợp | Nội dung thông báo |
|---|-----------|-------------------|
| 1 | Bỏ trống trường bắt buộc | Vui lòng không bỏ trống trường bắt buộc |
| 2 | Mật khẩu không đúng định dạng | Mật khẩu không đúng định dạng. Mật khẩu có độ dài 8-15 ký tự và phải bao gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt |
| 3 | Email không đúng định dạng | Email không đúng định dạng |

**Danh sách lỗi (kết quả từ CQT):**

| # | Trường hợp | Nội dung thông báo |
|---|-----------|-------------------|
| 1 | Lỗi đường truyền | Có lỗi xảy ra trong quá trình xử lý |
| 2 | Tài khoản hoặc mật khẩu bị lỗi (Khóa tài khoản / Mật khẩu không đúng / Tài khoản không tồn tại) | Vui lòng kiểm tra lại thông tin Tài khoản hoặc mật khẩu |

### Luồng 3: Người dùng nhấn nút "Lưu"

| Bước | Thao tác | Tác nhân | Mô tả |
|------|----------|----------|-------|
| 1 | Nhấn nút "Lưu" | Web Client | Kiểm tra validate dữ liệu. **Không hợp lệ** → Hiển thị lỗi. **Hợp lệ** → Gửi yêu cầu lưu thông tin cấu hình xuống BE Server |
| 2 | Xử lý lưu dữ liệu | BE Server | Truy vấn dữ liệu cấu hình trong DB theo thông tin MST của user. Cấu hình lần đầu → Thêm mới bản ghi. Cấu hình lần sau → Update bản ghi theo giá trị mới. Trả kết quả cho Web Client |
| 3 | Hiển thị kết quả | Web Client | **Timeout** → Thông báo "Có lỗi trong quá trình xử lý. Vui lòng thử lại". **Không thành công** → Hiển thị lỗi tương ứng. **Thành công** → Thông báo "Cấu hình thông tin đồng bộ hóa đơn thành công". **Navigate về trang chủ (/)** . Lưu thông tin ngày tạo, người tạo |

**Danh sách lỗi (lưu):**

| # | Trường hợp | Nội dung thông báo |
|---|-----------|-------------------|
| 1 | Bỏ trống trường bắt buộc | Vui lòng không bỏ trống trường bắt buộc |
| 2 | Email không đúng định dạng | Email không đúng định dạng |
