# 📘 Review API List

## Base URL
`/api/reviews`

---

## 1. Create Review
- **Method:** POST  
- **Endpoint:** `/api/reviews`  
- **Mô tả:** Tạo đánh giá cho sách (mỗi user chỉ được review 1 lần / book)

### Body Params

| Trường    | Kiểu dữ liệu | Bắt buộc | Mô tả |
|-----------|-------------|----------|------|
| `bookId`  | ObjectId    | ✔️       | ID sách |
| `rating`  | Number      | ✔️       | Điểm (1–5) |
| `comment` | String      | ❌       | Nội dung đánh giá |

### Validation

- `bookId`: ObjectId hợp lệ  
- `rating`: `1 ≤ rating ≤ 5`  
- `comment ≤ 1000 ký tự`  
- Book phải tồn tại và `active`

### Business Logic

1. Validate input  

2. Lấy `userId` từ auth  

3. Kiểm tra:
```js
đã tồn tại review với (bookId + userId) → nếu có → trả lỗi 409
```
4. Tạo review:
```js
status = active
```
5. Lưu database
6. Update rating
```
ratingAverage
ratingCount
```
### Response
#### 201 Created
```json
{
  "status": "success",
  "data": {
    "_id": "review_01",
    "bookId": "book_01",
    "userId": "user_01",
    "rating": 5,
    "comment": "Sách rất hay!",
    "createdAt": "2026-04-23T10:00:00Z"
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "POST /api/reviews",
  "message": "Validation Error"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "POST /api/reviews",
  "message": "Book not found"
}
```
#### 409 Conflict
```json
{
  "status": "error",
  "endpoint": "POST /api/reviews",
  "message": "User already reviewed this book"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "POST /api/reviews",
  "message": "Failed to create review"
}
```
## 2. Get Reviews (List)

- **Method:** GET  
- **Endpoint:** `/api/reviews`  
- **Mô tả:** Lấy danh sách review, hỗ trợ filter và phân trang  


### Query Params

| Param     | Kiểu   | Bắt buộc | Mô tả |
|-----------|--------|----------|------|
| `bookId`  | String | ❌       | Lọc theo sách |
| `rating`  | Number | ❌       | Lọc theo số sao (1–5) |
| `status`  | String | ❌       | `active` / `hidden` (admin) |
| `page`    | Number | ❌       | Trang (default: 1) |
| `limit`   | Number | ❌       | Số lượng (default: 10, max: 50) |


### Validation

- `bookId`: ObjectId hợp lệ (nếu có)  
- `rating`: `1 ≤ rating ≤ 5`  
- `status`: `active` / `hidden`  
- `page ≥ 1`  
- `limit`: 1 → 50  


### Business Logic

1. Build filter:
   - Mặc định:
     ```
     status = active
     ```
   - Nếu có `bookId`:
     ```
     bookId = input
     ```
   - Nếu có `rating`:
     ```
     rating = input
     ```

2. (Admin only)
   - Cho phép filter theo `status`  

3. Sort: `createdAt DESC`
4. Pagination: `skip = (page - 1) * limit`

5. Query database:
- lấy danh sách review  
- đếm tổng (`total`)  


### Response

#### 200 OK
```json id="review_list_success_final"
{
"status": "success",
"data": {
 "items": [
   {
     "_id": "review_01",
     "bookId": "book_01",
     "userId": "user_01",
     "rating": 5,
     "comment": "Sách rất hay!",
     "createdAt": "2026-04-23T10:00:00Z"
   }
 ],
 "pagination": {
   "page": 1,
   "limit": 10,
   "total": 25
 }
}
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews",
  "message": "Invalid query parameters"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews",
  "message": "Failed to fetch reviews"
}
```

## 3. Get Review Detail

- **Method:** GET  
- **Endpoint:** `/api/reviews/:id`  
- **Mô tả:** Lấy chi tiết review theo ID  



### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của review |



### Validation

- `id`: ObjectId hợp lệ  


### Business Logic

1. Validate `id`  

2. Tìm review theo `id`  

3. Nếu không tồn tại → 404  

4. Nếu `status = hidden`:
   - Chỉ admin hoặc owner (user tạo review) mới xem được  

5. Trả dữ liệu  



### Response

#### 200 OK
```json id="review_detail_success"
{
  "status": "success",
  "data": {
    "_id": "review_01",
    "bookId": "book_01",
    "userId": "user_01",
    "rating": 5,
    "comment": "Sách rất hay!",
    "status": "active",
    "createdAt": "2026-04-23T10:00:00Z",
    "updatedAt": "2026-04-23T10:00:00Z"
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/:id",
  "message": "Invalid review id"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/:id",
  "message": "Review not found"
}
```
#### 403 Forbidden
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/:id",
  "message": "You are not allowed to view this review"
}
```
---

## 4. Update Review
## 4. Update Review

- **Method:** PUT  
- **Endpoint:** `/api/reviews/:id`  
- **Mô tả:** Cập nhật nội dung review (rating, comment)

---

### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của review |

---

### Body Params

| Trường    | Kiểu dữ liệu | Bắt buộc | Mô tả |
|-----------|-------------|----------|------|
| `rating`  | Number      | ❌       | Điểm (1–5) |
| `comment` | String      | ❌       | Nội dung |

---

### Validation

- `id`: ObjectId hợp lệ  
- `rating`: `1 ≤ rating ≤ 5` (nếu có)  
- `comment ≤ 1000 ký tự`  
- Phải có ít nhất 1 field để update  

---

### Business Logic

1. Validate `id`  

2. Tìm review theo `id`  
→ nếu không tồn tại → 404  

3. Kiểm tra quyền:
```js
userId === review.userId OR admin
```
→ nếu không → 403
4. Update:
- `rating`
- `comment`
5. Lưu database
6. Recalculate rating
- `ratingAverage`
- `ratingCount`
### Response
#### 200 OK
```json
{
  "status": "success",
  "data": {
    "message": "Review updated successfully"
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "PUT /api/reviews/:id",
  "message": "Validation Error"
}
```
#### 403 Forbidden
```json
{
  "status": "error",
  "endpoint": "PUT /api/reviews/:id",
  "message": "You are not allowed to update this review"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "PUT /api/reviews/:id",
  "message": "Review not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "PUT /api/reviews/:id",
  "message": "Failed to update review"
}
```
---

## 5. Delete Review
- **Method:** DELETE  
- **Endpoint:** `/api/reviews/:id`  
- **Mô tả:** Xoá review (soft delete)
### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của review |

### Validation

- `id`: ObjectId hợp lệ 

### Business Logic

1. Validate `id`  

2. Tìm review theo `id`  
→ nếu không tồn tại → 404  

3. Kiểm tra quyền:
```js
userId === review.userId OR admin
```
→ nếu không → 403
4. Soft delete:
```js
status = hidden
``` id="rev_del_soft"
```
5. Lưu database  

6. Recalculate rating (QUAN TRỌNG):
```js id="rev_del_sync"
ratingAverage
ratingCount
```
### Response
#### 200 OK
```json
{
  "status": "success",
  "data": {
    "message": "Review deleted successfully"
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "DELETE /api/reviews/:id",
  "message": "Invalid review id"
}
```
#### 403 Forbidden
```json
{
  "status": "error",
  "endpoint": "DELETE /api/reviews/:id",
  "message": "You are not allowed to delete this review"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "DELETE /api/reviews/:id",
  "message": "Review not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "DELETE /api/reviews/:id",
  "message": "Failed to delete review"
}
```
---

## 6. Get Reviews by Book
- **GET** `/api/reviews/book/:bookId`  
→ Lấy review theo sách  

---

## 7. Get My Reviews
- **Method:** GET  
- **Endpoint:** `/api/reviews/book/:bookId`  
- **Mô tả:** Lấy danh sách review theo sách, hỗ trợ filter, sort và phân trang 
### Path Params

| Param    | Kiểu   | Bắt buộc | Mô tả |
|----------|--------|----------|------|
| `bookId` | String | ✔️       | ID của book |

### Query Params

| Param     | Kiểu   | Bắt buộc | Mô tả |
|-----------|--------|----------|------|
| `rating`  | Number | ❌       | Lọc theo số sao (1–5) |
| `sortBy`  | String | ❌       | `createdAt` / `rating` |
| `order`   | String | ❌       | `asc` / `desc` |
| `page`    | Number | ❌       | Trang (default: 1) |
| `limit`   | Number | ❌       | Số lượng (default: 10, max: 50) |

### Validation

- `bookId`: ObjectId hợp lệ  
- `rating`: `1 ≤ rating ≤ 5` (nếu có)  
- `sortBy`: `createdAt` / `rating`  
- `order`: `asc` / `desc`  
- `page ≥ 1`  
- `limit`: 1 → 50  

### Business Logic

1. Validate `bookId`  

2. Kiểm tra book tồn tại  
→ nếu không → 404  

3. Build filter:
```js
bookId = input
status = active
```
4. Nếu có `rating`:
```js
rating = input
```
5. Sort:
- Mặc định: `createdAt DESC`
- Nếu có `sortBy`: `sortBy + order`
6. Pagination: 
```js
skip = (page - 1) * limit
```
7. Query database:
- lấy danh sách review
- đếm tổng (`total`)
### Response
#### 200 OK
```json
{
  "status": "success",
  "data": {
    "items": [
      {
        "_id": "review_01",
        "userId": "user_01",
        "rating": 5,
        "comment": "Sách rất hay!",
        "createdAt": "2026-04-23T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 30
    }
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/book/:bookId",
  "message": "Invalid book id"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/book/:bookId",
  "message": "Book not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "GET /api/reviews/book/:bookId",
  "message": "Book not found"
}
```
---

## 8. Toggle Review Status (Admin)
## 7. Toggle Review Status

- **Method:** PATCH  
- **Endpoint:** `/api/reviews/:id/toggle-status`  
- **Mô tả:** Ẩn / hiện review (dành cho admin)

---

### Path Params

| Param | Kiểu   | Bắt buộc | Mô tả |
|-------|--------|----------|------|
| `id`  | String | ✔️       | ID của review |

---

### Validation

- `id`: ObjectId hợp lệ  

---

### Business Logic

1. Validate `id`  

2. Tìm review theo `id`  
→ nếu không tồn tại → 404  

3. Kiểm tra quyền:
```js
admin only
```
→ nếu không → 403
4. Toggle status:
```js
if (status === "active") {
  status = "hidden"
} else {
  status = "active"
}
```
5. Lưu database
6. Recalculate rating
- `ratingAverage`
- `ratingCount`
### Response
#### 200 OK
```json
{
  "status": "success",
  "data": {
    "message": "Review status updated successfully"
  }
}
```
#### 400 Bad Request
```json
{
  "status": "error",
  "endpoint": "PATCH /api/reviews/:id/toggle-status",
  "message": "Invalid review id"
}
```
#### 403 Forbidden
```json
{
  "status": "error",
  "endpoint": "PATCH /api/reviews/:id/toggle-status",
  "message": "Admin access required"
}
```
#### 404 Not Found
```json
{
  "status": "error",
  "endpoint": "PATCH /api/reviews/:id/toggle-status",
  "message": "Review not found"
}
```
#### 500 Internal Server Error
```json
{
  "status": "error",
  "endpoint": "PATCH /api/reviews/:id/toggle-status",
  "message": "Failed to update review status"
}
```
---