# 📘 Category API List (Full)

- Base URL: `/api/categories`
- Content-Type: `application/json`

---

## 1. Create Category
- **Method:** POST  
- **Endpoint:** `/api/categories`  
- **Mô tả:** Tạo danh mục mới  

### Body Params
- `name` (string, required)
- `description` (string, optional)
- `parentId` (ObjectId, optional)
- `image` (string, optional)
- `sortOrder` (number, optional)
- `isFeatured` (boolean, optional)

### Validation
- `name` 
    - Bắt buộc
    - Độ dài từ 1–200 ký tự
    - Trim khoảng trắng đầu/cuối
- `parentId`
    - Nếu truyền → phải tồn tại trong database
- `sortOrder`
    - Giá trị ≥ 0

### Business Logic
1. Chuẩn hoá dữ liệu đầu vào (`name`, trim)
2. Generate `slug` từ `name`
3. Kiểm tra trùng `slug`
4. Nếu có `parentId`:
    - Lấy category cha từ database
    - Tạo ancestors: `ancestors` = [...parent.ancestors, parent._id]
5. Nếu không có `parentId`:
    `ancestors` = []
6. Lưu databse

### Response
- 201: Created  
```json
{
  "status": "success",
  "data": {
    "_id": "64fabc123",
    "name": "Tiểu thuyết",
    "slug": "tieu-thuyet",
    "description": "Danh mục tiểu thuyết",
    "parentId": "64fabc001",
    "ancestors": ["64froot", "64fabc001"],
    "image": "https://example.com/image.jpg",
    "sortOrder": 0,
    "isFeatured": false,
    "status": "active",
    "createdAt": "2026-04-21T10:00:00Z",
    "updatedAt": "2026-04-21T10:00:00Z"
  }
}
```
- 400: Bad Request
```json
{
  "status": "error",
  "endpoint": "POST /api/categories",
  "message": "Validation Error",
  "details": "Name is required"
}
```  
- 404: Not Found 
```json
{
  "status": "error",
  "endpoint": "POST /api/categories",
  "message": "Parent category not found"
}
```
- 409: Conflict  
```json
{
  "status": "error",
  "endpoint": "POST /api/categories",
  "message": "Slug already exists"
}
```
---

## 2. Get Categories (List)
- **Method:** GET  
- **Endpoint:** `/api/categories`  
- **Mô tả:** Lấy danh sách danh mục  

### Query Params

| Param      | Kiểu   | Bắt buộc | Mô tả |
|------------|--------|----------|------|
| `parentId` | String | ❌       | Lọc theo danh mục cha (null để lấy root) |
| `status`   | String | ❌       | `active` / `inactive` |
| `keyword`  | String | ❌       | Tìm kiếm theo tên (regex) |
| `page`     | Number | ❌       | Trang (default: 1) |
| `limit`    | Number | ❌       | Số lượng item (default: 10) |

### Business Logic

1. Build filter:
   - Nếu có `parentId` → filter theo `parentId`
   - Nếu có `status` → filter theo `status`
   - Nếu có `keyword` → tìm theo `name` (regex, không phân biệt hoa thường)
2. Áp dụng pagination:
   - `skip = (page - 1) * limit`
   - `limit`
3. Trả về danh sách + thông tin phân trang  

### Response Success

#### 200 OK
```json id="list_success"
{
  "status": "success",
  "data": {
    "items": [
      {
        "_id": "cat_01",
        "name": "Sách",
        "slug": "sach",
        "parentId": null,
        "status": "active"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 50
    }
  }
}
```
### Error Response
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/categories",
  "message": "Invalid query parameters"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/categories",
  "message": "Failed to fetch categories"
}
```
---

## 3. Get Category Detail
- **Method:** GET  
- **Endpoint:** `/api/categories/:id`  
- **Mô tả:** Lấy thông tin chi tiết của một danh mục theo Id


### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của category |

---
### Business Logic

1. Validate `id` (đúng format ObjectId)  
2. Tìm category theo `_id`  
3. Nếu không tồn tại → trả lỗi 404  
4. Trả về dữ liệu category  

---
### Response
- 200: OK  
```json id="detail_success"
{
  "status": "success",
  "data": {
    "_id": "cat_01",
    "name": "Tiểu thuyết",
    "slug": "tieu-thuyet",
    "description": "Danh mục tiểu thuyết",
    "parentId": "cat_02",
    "ancestors": ["cat_root", "cat_02"],
    "image": "https://example.com/image.jpg",
    "sortOrder": 0,
    "isFeatured": false,
    "status": "active",
    "bookCount": 120,
    "createdAt": "2026-04-21T10:00:00Z",
    "updatedAt": "2026-04-21T10:00:00Z"
  }
}
```
- 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id",
  "message": "Invalid category id"
}
```
- 404: Not found  
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id",
  "message": "Category not found"
}
```
- 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id",
  "message": "Failed to fetch category"
}
```
---
## 4. Update Category
- **Method:** PUT  
- **Endpoint:** `/api/categories/:id`  
- **Mô tả:** Cập nhật danh mục  
---
### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của category |
---
### Body Params

| Trường        | Kiểu dữ liệu | Bắt buộc | Mô tả |
|---------------|-------------|----------|------|
| `name`        | String      | ❌       | Tên danh mục (1–200 ký tự) |
| `description` | String      | ❌       | Mô tả danh mục (tối đa 1000 ký tự) |
| `parentId`    | ObjectId    | ❌       | ID danh mục cha (không được là chính nó) |
| `image`       | String      | ❌       | URL ảnh đại diện (http/https) |
| `sortOrder`   | Number      | ❌       | Thứ tự hiển thị (≥ 0) |
| `isFeatured`  | Boolean     | ❌       | Đánh dấu danh mục nổi bật |
| `status`      | String      | ❌       | Trạng thái: `active` / `inactive` |

### Response
- 200: Updated  
```json
{
  "status": "success",
  "data": {
    "message": "Category updated successfully"
  }
}
```
- 400: Bad Request 
```json
{
  "status": "error",
  "endpoint": "PUT /api/categories/:id",
  "message": "Invalid input"
}
```
- 404: Not found  
```json
{
  "status": "error",
  "endpoint": "PUT /api/categories/:id",
  "message": "Category not found"
}
```
- 409: Conflict 
```json
{
  "status": "error",
  "endpoint": "PUT /api/categories/:id",
  "message": "Circular hierarchy detected"
}
```

---

## 5. Delete Category
- **Method:** DELETE  
- **Endpoint:** `/api/categories/:id`  
- **Mô tả:** Xoá danh mục, hỗ trợ xoá toàn bộ cây con hoặc chuyển danh mục con lên cấp cha  

### Query Params
- `mode`:
  - `cascade` (xoá cả cây con)
  - `reparent` (chuyển con lên cấp cha)
---
### Validation

- `id` phải là ObjectId hợp lệ  
- Category phải tồn tại  

---

### Business Logic

#### Mode: cascade (default)
1. Tìm category theo `id`  
2. Lấy toàn bộ descendants:
    find({ ancestors: id })
3. Xoá:
- Category hiện tại  
- Tất cả descendants  

---

#### Mode: reparent
1. Tìm category theo `id`  
2. Lấy `parentId` của category hiện tại  
3. Cập nhật toàn bộ children:
- `parentId = current.parentId`
- Rebuild `ancestors`  
4. Xoá category hiện tại  

---

### Response Success

#### 200 OK
```json id="delete_success"
{
"status": "success",
"data": {
 "message": "Category deleted successfully"
}
}
```
### Error Responses

#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "DELETE /api/categories/:id",
  "message": "Invalid category id"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "DELETE /api/categories/:id",
  "message": "Category not found"
}
```
#### 409 Conflict
```json
{
  "status": "error",
  "endpoint": "DELETE /api/categories/:id",
  "message": "Cannot delete category with related data"
}
```
---

## 6. Get Category Tree
- **Method:** GET  
- **Endpoint:** `/api/categories/tree`  
- **Mô tả:** Lấy danh sách category dạng cây (nested), phục vụ hiển thị menu đa cấp 
---
### Query Params (Optional)

| Param       | Kiểu   | Bắt buộc | Mô tả |
|-------------|--------|----------|------|
| `status`    | String | ❌       | Lọc theo trạng thái (`active` / `inactive`) |
| `maxDepth`  | Number | ❌       | Giới hạn số cấp của cây |
| `rootOnly`  | Boolean| ❌       | Chỉ lấy category cấp cao nhất (default: false) |
---
### Business Logic

1. Lấy toàn bộ category từ database (có thể filter theo `status`)  
2. Tạo map theo `_id`  
3. Duyệt danh sách:
   - Nếu `parentId = null` → node gốc  
   - Nếu có `parentId` → push vào `children` của parent  
4. (Optional) Giới hạn theo `maxDepth`  
5. Trả về cấu trúc tree  
---

### Response Success

#### 200 OK
```json id="tree_success"
{
  "status": "success",
  "data": [
    {
      "_id": "cat_root",
      "name": "Sách",
      "slug": "sach",
      "children": [
        {
          "_id": "cat_01",
          "name": "Văn học",
          "slug": "van-hoc",
          "children": [
            {
              "_id": "cat_02",
              "name": "Tiểu thuyết",
              "slug": "tieu-thuyet",
              "children": []
            }
          ]
        }
      ]
    }
  ]
} 
```
---
### Error Responses

#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/tree",
  "message": "Failed to build category tree"
}
```

---
## 7. Get Breadcrumb
- **Method:** GET  
- **Endpoint:** `/api/categories/:id/breadcrumb`  
- **Mô tả:** ấy đường dẫn danh mục (breadcrumb) từ root → category hiện tại
---
### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của category |

---
### Business Logic

1. Validate `id` (ObjectId hợp lệ)  
2. Tìm category theo `id`  
3. Nếu không tồn tại → trả lỗi 404  
4. Lấy danh sách `ancestors`  
5. Query các category theo `_id IN ancestors`  
6. Sắp xếp theo thứ tự trong `ancestors`  
7. Append category hiện tại vào cuối  
8. Trả về breadcrumb  
---

### Response Success

#### 200 OK
```json id="breadcrumb_success"
{
  "status": "success",
  "data": [
    { "_id": "cat_root", "name": "Sách", "slug": "sach" },
    { "_id": "cat_01", "name": "Văn học", "slug": "van-hoc" },
    { "_id": "cat_02", "name": "Tiểu thuyết", "slug": "tieu-thuyet" }
  ]
}
```
### Error Responses

#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/breadcrumb",
  "message": "Invalid category id"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/breadcrumb",
  "message": "Category not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/breadcrumb",
  "message": "Failed to fetch breadcrumb"
}
```
---

## 8. Get Descendants
- **Method:** GET  
- **Endpoint:** `/api/categories/:id/descendants`  
- **Mô tả:** LLấy toàn bộ danh mục con (mọi cấp) của một category   
---
### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của category |
---
### Query Params (Optional)

| Param    | Kiểu   | Bắt buộc | Mô tả |
|----------|--------|----------|------|
| `depth`  | Number | ❌       | Giới hạn số cấp con |
| `status` | String | ❌       | Lọc theo trạng thái (`active` / `inactive`) |

---
### Business Logic

1. Validate `id` (ObjectId hợp lệ)  
2. Kiểm tra category tồn tại  
3. Query danh sách descendants: find({ ancestors: id })
4. (Optional) Lọc theo `status`  
5. (Optional) Giới hạn theo `depth`  
6. Trả về danh sách category con  
---
### Response Success

#### 200 OK
```json id="desc_success"
{
"status": "success",
"data": [
 {
   "_id": "cat_01",
   "name": "Văn học",
   "slug": "van-hoc",
   "parentId": "cat_root"
 },
 {
   "_id": "cat_02",
   "name": "Tiểu thuyết",
   "slug": "tieu-thuyet",
   "parentId": "cat_01"
 }
]
}
```
### Error Responses

#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/descendants",
  "message": "Invalid category id"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/descendants",
  "message": "Category not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/categories/:id/descendants",
  "message": "Failed to fetch descendants"
}
```
---
## 9. Toggle Status
- **Method:** PATCH  
- **Endpoint:** `/api/categories/:id/status`  
- **Mô tả:** Cập nhật trạng thái (`active` / `inactive`) của category  
---
### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của category |
---

### Body
```json
{
  "status": "active"
}
```
### Response Success

#### 200 OK
```json
{
  "status": "success",
  "data": {
    "_id": "cat_01",
    "status": "inactive"
  }
}
```
### Error Responses

#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "PATCH /api/categories/:id/status",
  "message": "Invalid status value"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "PATCH /api/categories/:id/status",
  "message": "Category not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "PATCH /api/categories/:id/status",
  "message": "Failed to update category status"
}
```