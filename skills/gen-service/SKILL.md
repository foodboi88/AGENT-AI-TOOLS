---
name: gen-service
description: |
  Sinh file Angular Service từ API spec (swagger JSON hoặc api-spec.md).
  Tạo service lib Nx với các method gọi API: list, detail, create, update, delete, export.
---

# Skill: Gen Service – Sinh Angular service từ API spec

## Mục đích

Đọc file API spec và sinh ra Angular service với các method tương ứng từng endpoint.

---

## Thông tin cần biết

1. **Tên feature** (kebab-case + PascalCase): ví dụ `customer` / `CustomerService`
2. **File API spec**: `.agent/features/{feature}/docs/api-docs.json` hoặc `api-spec.md`
3. **Danh sách API cần dùng** (từ README.md)
4. **Ứng dụng nào** → quyết định import environment từ đâu

---

## Bước 1: Kiểm tra service lib đã tồn tại chưa

Hỏi người dùng có muốn sinh vào 1 file đã có sẵn hay không, 
- Nếu không thì tạo lib mới bằng lệnh Nx:
  ```bash
  npx nx g @nrwl/angular:library {feature} --directory=services/{feature}
  ```
- Nếu muốn sử dụng file đã có sẵn thì hỏi dev xem file nào, sau đó mở file service hiện tại và bổ sung method

## Bước 2: Sinh service

File: `libs/services/{feature}/src/lib/{feature}.service.ts`
Lưu ý: 
- Sử dụng interface đã có sẵn hoặc vừa được gen bằng skill gen-interface tại `@invoice-mass/interfaces`, nếu như không biết là ở file nào thì hỏi dev
- Check xem enum để dùng cho api-path đã được định nghĩa chưa, nếu chưa thì bảo dev tự tạo trước

### Template chuẩn (tham khảo từ CustomerService có sẵn)

```typescript
import { HttpClient, HttpContext } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '@invoice-mass/environments/{app}';
import { HelperService } from '@invoice-mass/services/helper';
import { ApiService } from '@invoice-mass/services/api';
import {
  IResponse,
  IDataResponse,
  I{Feature}Data,
  I{Feature}Search,
  I{Feature}Request,
} from '@invoice-mass/interfaces';

@Injectable({ providedIn: 'root' })
export class {Feature}Service {
  private get baseUrl() {
    return `${environment.baseUrl}{api-path}`;
    // Ví dụ: `${environment.baseUrl}customers`
    // Hoặc: `${environment.baseUrl}${WCEnpoints.{Feature}}`
  }

  constructor(
    private httpClient: HttpClient,
    private helperService: HelperService,
    private apiService: ApiService
  ) {}

  // Sinh method cho TỪNG API trong danh sách README.md
  // Pattern cho từng loại:

  // GET list (có phân trang)
  getList(params: I{Feature}Search): Observable<IResponse<IDataResponse<I{Feature}Data[]>>> {
    const qr = this.helperService.createQueryString(params);
    return this.httpClient.get<IResponse<IDataResponse<I{Feature}Data[]>>>(`${this.baseUrl}?${qr}`);
  }

  // GET detail
  getDetail(id: number | string): Observable<IResponse<I{Feature}Data>> {
    return this.httpClient.get<IResponse<I{Feature}Data>>(`${this.baseUrl}/${id}`);
  }

  // POST create
  create(body: I{Feature}Request): Observable<IResponse<any>> {
    return this.httpClient.post<IResponse<any>>(this.baseUrl, body);
  }

  // PUT update
  update(id: number | string, body: I{Feature}Request): Observable<IResponse<any>> {
    return this.httpClient.put<IResponse<any>>(`${this.baseUrl}/${id}`, body);
  }

  // DELETE
  delete(id: number | string): Observable<IResponse<any>> {
    return this.httpClient.delete<IResponse<any>>(`${this.baseUrl}/${id}`);
  }

  // Export Excel
  export(params: I{Feature}Search, fileName: string) {
    return this.apiService.export(params, `${this.baseUrl}/export-excel`, fileName);
  }
}
```

## Bước 3: Export service

Đảm bảo file `libs/services/{feature}/src/index.ts` có:
```typescript
export * from './lib/{feature}.service';
```

## Quy tắc

1. Service chỉ return `Observable` — **KHÔNG subscribe** trong service
2. Dùng `httpClient` (không phải `http`) — theo convention project
3. Dùng `HelperService.createQueryString()` cho GET params
4. URL path lấy từ swagger spec: nhìn vào `paths` object trong JSON
5. Import environment đúng app:
   - `@invoice-mass/environments/web-client`
   - `@invoice-mass/environments/backoffice`
6. **Chỉ sinh method cho các API được liệt kê trong README.md** — không sinh thừa
7. Nếu API dùng endpoint enum (`WCEnpoints`) → kiểm tra enum đã có chưa, báo USER nếu thiếu

## Khi thiếu thông tin

- Nếu không rõ response type → dùng `Observable<IResponse<any>>` tạm, ghi TODO
- Nếu API có path param phức tạp → hỏi USER về naming convention
