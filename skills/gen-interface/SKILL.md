---
name: gen-interface
description: |
  Sinh file interface TypeScript từ API spec (swagger JSON hoặc api-spec.md).
  Tạo các interface: Search, Data, Request cho một chức năng.
---

# Skill: Gen Interface – Sinh interface từ API spec

## Mục đích

Đọc file API spec (swagger .json hoặc .md) và sinh ra các TypeScript interface cần thiết cho chức năng.

---

## Thông tin cần biết

1. **Tên feature** (PascalCase): ví dụ `InputInvoiceSync`, `Customer`
2. **File API spec nằm ở đâu**: ví dụ `.agent/features/{feature}/docs/api-docs.json`
3. **Danh sách API cần dùng** (từ README.md): chỉ sinh interface cho các API được liệt kê

---

## Đường dẫn file output

```
libs/interfaces/src/lib/{feature}.interface.ts     ← Hỏi xem dev có muốn thêm interface vào file cũ không, hỏi là file nào. Nếu không thì tạo file mới
libs/interfaces/src/index.ts                       ← Bổ sung export khi tạo file interface mới
```

## Template

```typescript
// ===== {TÊN CHỨC NĂNG} =====

// Search/Filter params (cho GET list)
export interface I{Feature}Search {
  pageNumber?: number;
  pageSize?: number;
  // ... các filter fields từ API request params
}

// Data item (từ API response)
export interface I{Feature}Data {
  id?: number;
  stringId?: string;
  // ... các fields từ API response body
}

// Create/Update request body (cho POST/PUT)
export interface I{Feature}Request {
  // ... các fields từ API request body
}

// Thêm interface phụ nếu API trả về nested object
// export interface I{Feature}Detail { ... }
// export interface I{Feature}Config { ... }
```

## Quy tắc

1. **Prefix `I`** cho tên interface: `ICustomerData`, `IInputInvoiceSyncSearch`
2. **Tất cả fields dùng optional** (`?`) — vì response có thể thiếu field
3. **Đọc kỹ response JSON** trong swagger để xác định đúng kiểu dữ liệu:
   - `"type": "string"` → `string`
   - `"type": "integer"` / `"type": "number"` → `number`
   - `"type": "boolean"` → `boolean`
   - `"type": "array", "items": { "$ref": "..." }` → `IXxx[]`
   - `"type": "string", "format": "date-time"` → `string` (hoặc `Date`)
4. **Không đặt interface chung** (như `IResponse`, `IDataResponse`) — chúng đã có sẵn tại `@invoice-mass/interfaces`
5. Sau khi tạo file, **BẮT BUỘC** thêm export vào `libs/interfaces/src/index.ts`:
   ```typescript
   export * from './lib/{feature}.interface';
   ```

## Khi thiếu thông tin

- Nếu API spec chỉ có response mà không có request body → hỏi USER hoặc chỉ sinh `I{Feature}Data`
- Nếu field có enum values (status: 0/1/2) → ghi comment giải thích ý nghĩa, hỏi USER có muốn tạo enum riêng không
