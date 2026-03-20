---
trigger: always_on
---

# Angular Coding Standards – VNPAY Invoice Project

## 1. Change Detection Strategy

- **BẮT BUỘC**: Tất cả Page Component và Presentational Component PHẢI dùng `ChangeDetectionStrategy.OnPush`.

```typescript
@Component({
  selector: 'invoice-mass-xxx',
  templateUrl: './xxx.component.html',
  styleUrls: ['./xxx.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush, // MANDATORY
})
```

## 2. Unsubscribe Subscriptions (Chống Memory Leak)

- **BẮT BUỘC**: Mọi subscription trong component PHẢI được unsubscribe khi component bị destroy.
- Dùng pattern `Subject + takeUntil` (đã có sẵn trong project):

```typescript
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

export class XxxComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.someService.getData()
      .pipe(takeUntil(this.destroy$))
      .subscribe(data => { ... });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

- **KHÔNG được** để subscription trần (không có takeUntil hoặc unsubscribe).
- **NGOẠI LỆ**: Các subscription trong constructor hoặc một lần (như `afterClose`) cũng cần được gán và unsubscribe.

## 3. Cấu trúc Nx Lib

- Page lib path: `libs/pages/web-client/{domain}/{feature-name}/src/lib/`
- Service lib path: `libs/services/{service-name}/src/lib/`
- UI lib path: `libs/ui/{component-name}/src/lib/`
- Import alias luôn dùng `@invoice-mass/...` thay vì relative path dài.

## 4. Naming Convention

- **Component selector**: Prefix `invoice-mass-` (ví dụ: `invoice-mass-account`)
- **Module**: `PagesWebClient{Domain}{Feature}Module`
- **Service**: `{Feature}Service` (injectable root hoặc module-level)
- **Interface**: Prefix `I` (ví dụ: `IAccountData`, `IResponse`)
- **Enum**: Prefix `E` hoặc viết tắt rõ ràng (ví dụ: `EAccountType`, `Action`)
- **File naming**: kebab-case (ví dụ: `account-create.component.ts`)

## 5. Cấu trúc Component chuẩn

```typescript
@Component({ ... changeDetection: ChangeDetectionStrategy.OnPush })
export class XxxComponent implements OnInit, OnDestroy {
  // 1. ViewChild / ContentChild
  // 2. Input / Output properties
  // 3. Public properties
  // 4. Private properties
  private destroy$ = new Subject<void>();

  constructor(private readonly someService: SomeService) {}

  // 5. Lifecycle hooks
  ngOnInit(): void { ... }
  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  // 6. Public methods
  // 7. Private methods
  // 8. Getters (form controls)
}
```

## 6. HTTP Service Pattern

- Service PHẢI return `Observable` – KHÔNG được subscribe trong service.
- Dùng `HttpClient` trực tiếp, với typed response (`IResponse<T>`).
- URL base lấy từ `environment.baseUrl` + enum endpoint (`WCEnpoints`).

```typescript
@Injectable({ providedIn: 'root' })
export class XxxService {
  private get baseUrl() {
    return `${environment.baseUrl}${WCEnpoints.XxxEndpoint}`;
  }

  getList(params: IXxxSearch): Observable<IResponse<IDataResponse<IXxxData[]>>> {
    const qr = this.helperService.createQueryString(params);
    return this.http.get<IResponse<IDataResponse<IXxxData[]>>>(`${this.baseUrl}?${qr}`);
  }
}
```

## 7. Error Handling

- Luôn xử lý cả `next` và `error` callback trong subscribe.
- Dùng `NotificationService` để hiển thị lỗi: `this.notificationService.error('thong_bao', err?.message)`.

## 8. Form Pattern

- Dùng `ReactiveFormsModule` với `FormBuilder`.
- Validator custom dùng `ValidateService`.
- Getter cho từng control (ví dụ: `get emailControl() { return this.form.get('email'); }`).

## 9. Routing & Query Params

- Luôn dùng `ActivatedRoute` để đọc queryParams và `Router` để navigate.
- Pagination thông qua query params: `pageNumber`, `pageSize`.
- Sử dụng `takeUntil(this.destroy$)` khi subscribe `queryParams`.

## 10. Module Declaration

- Mỗi feature lib có 1 NgModule riêng với lazy loading.
- Import chỉ những module cần thiết (không import tất cả NzModule).
- `TranslateModule.forChild()` – KHÔNG dùng `forRoot()` trong feature module.

## 11. Template Rules

- Dùng `async` pipe khi có thể để tránh quản lý subscription thủ công.
- Tránh gọi function phức tạp trực tiếp trong template (gây re-render).
- Dùng `trackBy` trong `*ngFor`.
