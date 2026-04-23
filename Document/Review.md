# 📘 Review Schema

## 5. Review

### 5.1 Mô tả
Review dùng để lưu đánh giá và nhận xét của người dùng cho sách.  
Là **source of truth** cho:
- `ratingAverage`
- `ratingCount` trong Book  

---

### 5.2 Schema Definition

| Trường        | Kiểu dữ liệu | Bắt buộc | Mặc định | Mô tả |
|---------------|-------------|----------|----------|------|
| `_id`         | ObjectId    | ✔️       | auto     | ID |
| `bookId`      | ObjectId    | ✔️       | -        | ID sách |
| `userId`      | ObjectId    | ✔️       | -        | ID người dùng |
| `rating`      | Number      | ✔️       | -        | Điểm đánh giá (1–5) |
| `comment`     | String      | ❌       | -        | Nội dung đánh giá |
| `status`      | String      | ✔️       | active   | active / hidden |
| `createdAt`   | Date        | ✔️       | auto     | |
| `updatedAt`   | Date        | ✔️       | auto     | |

---

### 5.3 Ví dụ dữ liệu

```json
{
  "bookId": "book_01",
  "userId": "user_01",
  "rating": 5,
  "comment": "Sách rất hay, đáng đọc!",
  "status": "active"
}
```
### 5.4 Quan hệ dữ liệu
#### Review - Book
- Loại quan hệ: many-to-one
- Một book có nhiều review
- Review lưu `bookId`
#### Review – User
- Loại quan hệ: many-to-one
- Một user có nhiều review
- Review lưu userId
### 5.5 Indexing
- `bookId`
- `userId`
- `rating`
- `status`
### 5.6 Business Rules
#### 1. Rating
Giá trị: `1 ≤ rating ≤ 5`
#### 2. One Review Per User
Mỗi user chỉ được review 1 lần / book
#### 3. Update Review
Cho phép update:
- `rating`
- `comment`
#### 4. Delete Review
Soft delete: `status = hidden`
#### 5. Sync Rating
Khi: 
- tạo review
- update review
- xoá review
Phải update:
- `ratingAverage`
- `ratingCount`
#### 5. Rating Logic
##### Recalculate (safe)
```js
reviews = find({ bookId, status: active })

ratingCount = reviews.length
ratingAverage = sum(rating) / ratingCount
```
##### Incremental (fast)
```js
newAvg = (oldAvg * oldCount + newRating) / (oldCount + 1)
```




