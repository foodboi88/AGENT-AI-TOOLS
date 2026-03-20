---
name: gen-ui
description: |
  Dựng UI cho một chức năng Angular (HTML/SCSS/TS) dựa trên tài liệu BA, API Spec và ảnh mockup/screenshot. 
  Đảm bảo tuân thủ thiết kế và các chuẩn coding của dự án.
---

# Skill: Gen UI – Dựng giao diện Angular (UI-Only)

## Mục đích

Tạo ra phần giao diện (Template), kiểu dáng (Styling) và cấu trúc khởi tạo (Component Class) cho một chức năng mới. Giai đoạn này tập trung vào việc hiển thị đúng thiết kế, chưa yêu cầu logic nghiệp vụ phức tạp.

---

## Thông tin cần chuẩn bị

1.  **Feature README**: `.agent/features/{feature}/README.md` để nắm tổng quan.
2.  **Tài liệu BA**: File Markdown (`.md`) chứa mô tả chi tiết các trường hiển thị và luồng màn hình.
3.  **Screenshots**: Folder `.agent/features/{feature}/screenshots/` để tham khảo layout và màu sắc.
4.  **Interface**: Các file interface đã được gen tại `libs/interfaces/src/lib/` để map đúng field name.
5.  **Project Standards**: Tham khảo các component có sẵn để copy CSS và cấu trúc HTML (ví dụ: `account-create.component.html`).

---

## Quy trình thực hiện

### Bước 1: Phân tích Layout (UI Research)

1.  Mở ảnh screenshot để xác định:
    - Layout chung: Có `pageheader` không? Cấu trúc bao nhiêu `nz-card`?
    - Grid system: Sử dụng `nz-row`, `nz-col` như thế nào (thường là `nzLg="8"` hoặc `nzMd="12"`).
2.  Tìm kiếm trong project các màn hình có UI tương tự để tái sử dụng CSS classes.

### Bước 2: Dựng Template (HTML)

Xác định đây là dạng màn hình thêm, sửa, chi tiết hay danh sách theo ảnh và file tài liệu md. Nếu không thuộc các màn dạng này thì AI Agent tự gen theo ảnh screenshot.

1.  **Cấu trúc khung**:

    - Với các màn thêm, sửa, chi tiết (Create/Edit/Detail) thì dùng cấu trúc chuẩn sau:

    ```html
    <nz-space nzDirection="vertical" [nzSize]="20">
      <!-- Page Header -->
      <invoice-mass-pageheader *nzSpaceItem [countSegments]="2" [title]="title | translate"></invoice-mass-pageheader>

      <nz-card *nzSpaceItem class="ant-card-nopadding">
        <form nz-form [formGroup]="form" (ngSubmit)="submitForm()">
          <div class="ant-form-padding">
            <div nz-row [nzGutter]="[16, 16]">

              <!-- Chia cột: mỗi field dùng nzMd="12" (2 cột) hoặc nzMd="24" (full width) tùy màn hình -->
              <!-- Ví dụ: 2 field/hàng -->
              <div nz-col nzMd="12" [nzSpan]="24" class="gutter-row">
                <nz-form-item>
                  <nz-form-label [nzSpan]="24" nzRequired>{{ 'label' | translate }}</nz-form-label>
                  <nz-form-control [nzSpan]="24">
                    <!-- Input component -->
                  </nz-form-control>
                </nz-form-item>
              </div>

              <!-- 1 field/hàng (full width) -->
              <div nz-col nzMd="24" [nzSpan]="24" class="gutter-row">
                <nz-form-item>
                  <nz-form-label [nzSpan]="24">{{ 'label' | translate }}</nz-form-label>
                  <nz-form-control [nzSpan]="24">
                    <!-- Input component -->
                  </nz-form-control>
                </nz-form-item>
              </div>

            </div>
          </div>

          <!-- Footer Buttons -->
          <nz-divider class="mg0"></nz-divider>
          <div class="ant-form-padding">
            <div nz-row [nzGutter]="[12, 12]" nzJustify="end">
              <div nz-col>
                <button nz-button type="button" class="ant-btn-width-default" (click)="back()">{{ 'button.quay_lai' | translate }}</button>
              </div>
              <div nz-col *ngIf="!isView">
                <button nz-button nzType="primary" class="ant-btn-width-default" type="submit">{{ 'button.luu' | translate }}</button>
              </div>
            </div>
          </div>
        </form>
      </nz-card>
    </nz-space>
    ```

    > **Lưu ý quan trọng:**
    > - **KHÔNG dùng `nzLayout="horizontal"`** – luôn dùng vertical (mặc định), label phía trên, input phía dưới.
    > - **KHÔNG dùng `nzLg="16" nzMd="20"`** để bọc form – điều này sẽ làm form bị co hẹp.
    > - Dùng `nzMd="12"` cho 2 field/hàng, `nzMd="24"` cho 1 field/hàng.
    > - `nz-form-label [nzSpan]="24"` và `nz-form-control [nzSpan]="24"` luôn là 24.

    - Với các màn danh sách thì dùng cấu trúc sau:

    ```html
    <nz-space nzDirection="vertical" [nzSize]="16">
      <div *nzSpaceItem nz-row [nzGutter]="[12, 16]" nzAlign="middle">
        <div nz-col class="gutter-row flex-fill">
          <invoice-mass-pageheader [title]="title | translate"></invoice-mass-pageheader>
        </div>
        <div nz-col class="gutter-row">
          <div nz-row [nzGutter]="[12, 12]">
            <div nz-col class="gutter-row">
              <button nz-button nzType="primary" (click)="add()">
                <img src="assets/media/icon/active/ic-plus.svg" class="btn-icon icon-size-default" alt="" />
                {{ 'button.them_moi' | translate }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <invoice-mass-base-filter *nzSpaceItem [filterExpandKeys]="filterExpandKeys" [filterKeys]="filterKeys" [pageNumber]="pageNumber" [pageSize]="pageSize" (currentPageNumber)="search($event)"> </invoice-mass-base-filter>

      <nz-card *nzSpaceItem class="ant-card-nopadding">
        <invoice-mass-table [key]="DIRECTORY_ID" [total]="total" [dataTable]="data" [listTitleTable]="listTitleTable" (pageChange)="pageChange($event)">
          <ng-template #tableBody let-item="item" let-i="index">
            <td>{{ item.xxx }}</td>
            <td>{{ item.yyy | date: 'dd/MM/yyyy' }}</td>
          </ng-template>
        </invoice-mass-table>
      </nz-card>
    </nz-space>
    ```

2.  Template của từng thành phần: input, select box, range picker, date picker, textarea, ...:

- input:

```html
<nz-input-group [nzSuffix]="suffixUsernameInput" [nzSize]="nzSize">
  <input type="text" nz-input formControlName="username" invoiceMassNoneSpace invoiceMassNoneUnikey invoiceMassUsername [placeholder]="'placeholder.ten_dang_nhap'|translate" [ngClass]="{'ant-input-affix-wrapper-status-error': (usernameControl.invalid && (usernameControl.touched || usernameControl.dirty))}" maxlength="20" />
</nz-input-group>
```

- select box:

```html
<nz-form-item>
  <nz-form-label [nzSpan]="24" nzRequired>{{ 'label' | translate }}</nz-form-label>
  <nz-form-control [nzSpan]="24">
    <invoice-mass-select [formControlName]="'controlName'" [options]="options" [nzMode]="'default'" [nzPlaceHolder]="'placeholder' | translate"></invoice-mass-select>
  </nz-form-control>
</nz-form-item>
```

- range picker:

```html
<nz-form-item>
  <nz-form-label [nzSpan]="24" nzRequired>{{ 'label' | translate }}</nz-form-label>
  <nz-form-control [nzSpan]="24">
    <nz-range-picker [formControlName]="'controlName'" [nzPlaceHolder]="['placeholder1' | translate, 'placeholder2' | translate]" [nzFormat]="'dd/MM/yyyy'"></nz-range-picker>
  </nz-form-control>
</nz-form-item>
```

- date picker:

```html
<nz-form-item>
  <nz-form-label [nzSpan]="24" nzRequired>{{ 'label' | translate }}</nz-form-label>
  <nz-form-control [nzSpan]="24">
    <nz-date-picker [formControlName]="'controlName'" [nzPlaceHolder]="'placeholder' | translate" [nzFormat]="'dd/MM/yyyy'"></nz-date-picker>
  </nz-form-control>
</nz-form-item>
```

- textarea:

```html
<nz-form-item>
  <nz-form-label [nzSpan]="24" nzRequired>{{ 'label' | translate }}</nz-form-label>
  <nz-form-control [nzSpan]="24">
    <textarea nz-input [formControlName]="'controlName'" [nzAutosize]="{ minRows: 2, maxRows: 6 }"></textarea>
  </nz-form-control>
</nz-form-item>
```

3. Phân tích xem có mấy khối chính để chia grid:
   Hãy phân tích ảnh screenshot để xem là trên giao diện có bao nhiêu khối, các khối nằm với nhau như thế nào. Và trong các khối đó các trường nằm như thế nào. Rồi sử dụng nz-row, nz-col để chia grid hợp lý theo như tài liệu của ng-zorro version 14.
4. **Sử dụng Component của dự án**:
   - Page Header: `invoice-mass-pageheader`.
   - Select: `invoice-mass-select`.
   - Table: `invoice-mass-table`.
5. **i18n**: Luôn bọc text trong pipe `{{ 'key' | translate }}`.
6. **Icons**: Sử dụng đường dẫn `/assets/media/icon/...` (ví dụ: `assets/media/icon/default/ic-chevron-down.svg`).
7. **Pipes hiển thị**:
   - Ngày tháng: `| date: 'dd/MM/yyyy HH:mm:ss'`
   - Số tiền/Số lượng: `| number: PIPE_NUMBER_DEFAULT` (hoặc `DIGITS_INFO`, `DIGITS_NUMBER_VAT`).

### Bước 3: Dựng Component Class (TS)

1.  **Khai báo biến**: Tạo các biến tạm để phục vụ UI (ví dụ: `isLoading = false`, `isView = false`).
2.  **Khởi tạo Form**: Tạo `form: FormGroup` với các trường rỗng tương ứng với Interface.
3.  **Hàm sự kiện**: Tạo các hàm rỗng (dummy) cho các nút bấm:
    ```typescript
    submitForm(): void {
      console.log('Submit form', this.form.value);
    }
    back(): void {
      // Logic quay lại
    }
    ```
4.  **Constants**: Khai báo các hằng số pipe number nếu cần.

### Bước 4: Styling (SCSS)

1.  Hạn chế viết CSS thủ công nếu đã có class global.
2.  Sử dụng Tailwind CSS (nếu dự án có dùng) hoặc các utility classes của dự án (ví dụ: `mb24`, `mt16`, `pl0`).
3.  Nếu viết CSS riêng, hãy scoped trong file `.scss` của component và sử dụng biến màu của hệ thống.
4. Bỏ hết các class sử dụng trên html nhưng không có trong file scss.

### Bước 5: Thêm validate cho từng trường

1.  Dựa vào tài liệu BA cũng như các validate đã được sinh ở bước trước. Bổ sung phần code validate cho từng trường trên html.

2.  Mẫu code thông báo lỗi:

```html
<nz-form-control [nzSpan]="24">
  <nz-input-group [nzSuffix]="suffixEmailInput" [nzSize]="nzSize">
      <input type="text"
        nz-input
        invoiceMassNoneSpace
        invoiceMassNoneUnikey
        formControlName="email"
        [ngClass]="{'ant-input-affix-wrapper-status-error':  (emailControl.touched || emailControl.dirty) && emailControl.invalid}"
        placeholder="Nhập email" maxlength="50" />
  </nz-input-group>
  <ng-template #suffixEmailInput>
    <span nz-icon
      class="ant-input-clear-icon"
      nzTheme="fill"
      nzType="close-circle"
      (click)="clearFromControl(emailControl)"
      *ngIf="emailControl.value && !isView">
    </span>
  </ng-template>
  <ng-container>
    <div *ngIf="emailControl.invalid && (emailControl.touched || emailControl.dirty)" class="error-text">
      <p *ngIf="emailControl?.errors?.['pattern']">
        {{'valid.email_khong_dung_dinh_dang'|translate}}
      </p>
      <p *ngIf="emailControl?.errors?.['required']">
        {{'valid.vui_long_nhap'|translate: {field: 'email'} }}
      </p>
    </div>
  </ng-container>
</nz-form-control>
```

---

## Quy tắc quan trọng (MANDATORY)

1.  **Không bỏ sót Translate**: Tất cả label, placeholder, thông báo lỗi phải dùng `translate` pipe.
2.  **Đúng Interface**: Tên thuộc tính trong HTML (`formControlName`, `item.xxx`) phải trùng với Interface đã gen.
3.  **Responsive**: Luôn sử dụng `nz-row` và `nz-col` với các breakpoint `nzLg`, `nzMd`, `nzSm`.
