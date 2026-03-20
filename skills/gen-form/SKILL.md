---
name: gen-form
description: |
  Dựa vào tài liệu BA và API spec (api-docs.json), sinh logic khởi tạo Reactive Forms (initForm) 
  và các getters cho Angular components. Đảm bảo tên trường khớp với API để không cần mapper.
---

# Skill: Gen Form – Sinh logic Form Angular từ BA & API Spec

## Mục đích

Tự động hóa việc tạo `FormGroup`, các hàm khởi tạo form và getter controls trong component. Mục tiêu là:
1.  **Chính xác**: Tên field trong form phải khớp 100% với `api-docs.json` (Request/Response) để tránh việc phải map dữ liệu thủ công khi call API.
2.  **Tuân thủ**: Áp dụng đúng các rules validate từ tài liệu BA.
3.  **Tiêu chuẩn**: Tuân thủ Angular Coding Standards của dự án (Reactive Forms, Getters, OnPush).

---

## Thông tin cần chuẩn bị

1.  **Feature README**: `.agent/features/{feature}/README.md` để biết file BA nào cần đọc.
2.  **Tài liệu BA**: File Markdown (`.md`) đã được trích xuất từ tài liệu nghiệp vụ, chứa mô tả các trường và rule validate.
3.  **API Spec**: `.agent/features/{feature}/docs/api-docs.json` để lấy tên trường chính xác của các request Create/Update.
4.  **Component đích**: File `.ts` của component cần chèn logic form (thường nằm trong `libs/pages/web-client/{domain}/{feature}/src/lib/`).

---

## Quy trình thực hiện

### Bước 1: Thu thập ngữ cảnh (Research)

1.  Đọc `README.md` của feature để xác định file tài liệu BA liên quan.
2.  Mở tài liệu BA, xác định danh sách các form có trong màn hình (ví dụ: Form thêm mới, Form chỉnh sửa, Form tìm kiếm).
3.  **BẮT BUỘC HỎI USER**: "Tôi thấy có các form [Tên Form 1, Tên Form 2], bạn muốn tôi sinh logic cho form nào?"

### Bước 2: Phân tích & Mapping trường dữ liệu

Sau khi USER chọn form:
1.  Liệt kê các trường từ tài liệu BA (Nhãn, Kiểu dữ liệu, Ràng buộc).
2.  Đối chiếu với `api-docs.json` (tìm đến endpoint Create/Update tương ứng) để lấy đúng `field_name`.
3.  **Nếu có sự sai lệch** giữa tên trường trong BA và API (ví dụ: BA ghi "Số điện thoại", API dùng `phone_number`), hãy liệt kê và nhờ USER xác nhận trước khi viết code.

### Bước 3: Tìm kiếm Validator mẫu

1.  Dựa vào yêu cầu validate (ví dụ: email, MST, chỉ nhập số), hãy kiểm tra `ValidateService` (`libs/services/validate/src/lib/validate.service.ts`) xem đã có method xử lý chưa.
2.  Search trong codebase xem các component khác xử lý validate cho trường tương tự như thế nào để đảm bảo tính nhất quán.

### Bước 4: Sinh Code (Implementation)

Thực hiện chỉnh sửa file `.ts` của component:

1.  **Khai báo FormGroup**: Khai báo biến global `form: FormGroup;` (hoặc tên cụ thể như `addAccountForm`).
2.  **Inject Dependencies**: Đảm bảo đã inject `FormBuilder` và `ValidateService` vào constructor.
3.  **Hàm `initForm()`**:
    - Tạo hàm `private initForm(): void`.
    - Định nghĩa các controls dựa trên mapping ở Bước 2.
    - Thêm `Validators.required` và các custom validators từ `validateService`.
4.  **Lifecycle Hook**: Gọi `this.initForm()` trong `ngOnInit()`.
5.  **Getters cho Controls**: Tạo getter cho TỪNG control ở cuối class để template truy cập gọn gàng.

---

## Quy tắc quan trọng (MANDATORY)

1.  **Khớp API 100%**: Tên field trong `formControl` phải trùng với key trong API request.
2.  **Sử dụng Getters**: Bắt buộc tạo getter theo mẫu `get {fieldName}Control() { return this.form.get('{fieldName}'); }`.
3.  **OnPush Ready**: Chỉ thao tác với `form` object, không mutate dữ liệu trực tiếp để tương thích với `ChangeDetectionStrategy.OnPush`.
4.  **Error Handling**: Đảm bảo các validators phản ánh đúng các thông báo lỗi yêu cầu trong BA.

## Mẫu Output mong muốn

```typescript
// ... items from @invoice-mass/...
export class XxxComponent implements OnInit {
  form: FormGroup; // 1. Khai báo

  constructor(
    private fb: FormBuilder, // 2. Inject
    private validateService: ValidateService
  ) {}

  ngOnInit(): void {
    this.initForm(); // 3. Khởi tạo
  }

  private initForm(): void {
    this.form = this.fb.group({
      username: [null, [Validators.required, this.validateService.noWhitespace]], // 4. Mapping fields
      phoneNumber: [null, [this.validateService.checkPhone]],
    });
  }

  // 5. Getters cho template
  get usernameControl() {
    return this.form.get('username');
  }

  get phoneNumberControl() {
    return this.form.get('phoneNumber');
  }
}
```
