Category (Danh mục sách)

## 1. Mô tả
Category dùng để phân loại sách theo hệ thống phân cấp (hierarchical)

### 2.2 Schema Definition

| Trường        | Kiểu dữ liệu | Bắt buộc | Mặc định | Mô tả |
|---------------|-------------|----------|----------|------|
| `_id`         | ObjectId    | ✔️       | auto     | ID danh mục |
| `name`        | String      | ✔️       | -        | Tên danh mục |
| `slug`        | String      | ✔️       | auto     | URL thân thiện (unique) |
| `description` | String      | ❌       | -        | Mô tả |
| `parentId`    | ObjectId    | ❌       | null     | ID danh mục cha |
| `ancestors`   | ObjectId[]  | ❌       | [ ]       | Danh sách tổ tiên |
| `image`       | String      | ❌       | -        | Ảnh đại diện |
| `sortOrder`   | Number      | ❌       | 0        | Thứ tự hiển thị |
| `isFeatured`  | Boolean     | ❌       | false    | Danh mục nổi bật |
| `status`      | String      | ✔️       | active   | active / inactive |
| `bookCount`   | Number      | ❌       | 0        | Số lượng sách |
| `createdAt`   | Date        | ✔️       | auto     | Thời gian tạo |
| `updatedAt`   | Date        | ✔️       | auto     | Thời gian cập nhật |


## 3. Quan hệ dữ liệu
- Một category có thể có **0 hoặc 1 parent**
- Một category có thể có **nhiều category con**
- Quan hệ tự tham chiếu (self-reference) qua `parentId`

# 📘 Category Validation Rules


## 3. Quy tắc validate từng trường

### 3.1 `name`
- Bắt buộc (required)
- Kiểu: String
- Độ dài: 1 → 200 ký tự
- Trim khoảng trắng đầu/cuối
- Không được để trống

---

### 3.2 `slug`
- Bắt buộc (required)
- Kiểu: String
- Unique (không trùng)
- Chỉ gồm:
  - chữ thường (a-z)
  - số (0-9)
  - dấu gạch ngang (-)
- Không chứa khoảng trắng
- Được generate từ `name`

---

### 3.3 `description`
- Không bắt buộc
- Kiểu: String
- Tối đa: 1000 ký tự

---

### 3.4 `parentId`
- Không bắt buộc
- Kiểu: ObjectId
- Nếu có:
  - Phải tồn tại trong database
  - Không được bằng `_id` của chính nó
  - Không được tạo vòng lặp (circular reference)

---

### 3.5 `ancestors`
- Kiểu: Array<ObjectId>
- Không cần nhập từ client (auto generate)
- Phải phản ánh đúng chuỗi tổ tiên:
  - ancestors = parent.ancestors + parentId

---

### 3.6 `image`
- Không bắt buộc
- Kiểu: String (URL)
- Phải đúng định dạng URL (http/https)

---

### 3.7 `sortOrder`
- Không bắt buộc
- Kiểu: Number
- Giá trị >= 0

---

### 3.8 `isFeatured`
- Kiểu: Boolean
- Default: false

---

### 3.9 `status`
- Bắt buộc
- Kiểu: String
- Giá trị hợp lệ:
  - `active`
  - `inactive`

---

### 3.10 `bookCount`
- Kiểu: Number
- Giá trị >= 0
- Không cho nhập âm
- Có thể auto update từ hệ thống

---

### 3.11 `createdAt`, `updatedAt`
- Tự động sinh bởi hệ thống
- Không cho client chỉnh sửa

---

## 3. Validate logic nâng cao

### 3.1 Tránh vòng lặp (circular)
- Không cho phép:
  - A → B → C → A
- Khi update `parentId`:
  - Kiểm tra parent không nằm trong `ancestors` của chính nó

---

### 3.2 Kiểm tra parent hợp lệ
- Nếu `parentId` tồn tại:
  - Parent phải có `status = active`

---

### 3.3 Unique slug
- Không cho phép trùng `slug`
- Nếu trùng:
  - Có thể:
    - báo lỗi (recommended)
    - hoặc auto thêm suffix (vd: `tieu-thuyet-1`)

---

### 3.4 Soft rule 
- Không nên xoá category nếu:
  - đang có sách liên kết
  - đang có category con

---

## 4. Thứ tự validate (best practice)
1. Validate format (type, length)
2. Validate business (parent, circular)
3. Validate database (exist, unique)

---
