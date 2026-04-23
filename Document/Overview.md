# 📘 Backend Documentation - Book Management System

## 1. Overview

### 1.1 System Purpose
Hệ thống backend phục vụ website bán sách, cung cấp các chức năng:
- Quản lý danh mục (Category)
- Quản lý sách (Book)
- Quản lý người dùng (User)
- Xử lý đơn hàng (Order)

---

### 1.2 System Scope

#### Admin
- Quản lý danh mục
- Quản lý sách
- Quản lý đơn hàng

#### User
- Xem danh sách sách
- Lọc sách theo danh mục
- Xem chi tiết sách
- Mua sách

---

### 1.3 Tech Stack
- **Backend:** Node.js (Express)
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT

---

### 1.4 Architecture

Hệ thống áp dụng mô hình Layered Architecture:

#### Layers Description
- **Controller:** Xử lý request/response  
- **Service:** Xử lý business logic  
- **Model:** Tương tác với database  

---

### 1.5 Design Principles
- RESTful API design  
- Separation of concerns  
- Consistent response format (`status`, `data`)  


## API Specification
### Response Format
#### Success Response
```json
{
  "status": "success",
  "data": {}
}
```
#### Error Response
```json
{
  "status": "error",
  "endpoint": "POST /api/categories",
  "message": "Error message",
  "details": "Optional details"
}
```
