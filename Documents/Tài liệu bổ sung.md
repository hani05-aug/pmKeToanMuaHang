# Thiết kế cơ sở dữ liệu – Phần mềm kế toán mua hàng

> Tài liệu được soạn lại từ script `Database/script.sql` (SQL Server). Cột "Mô tả" là diễn giải nghiệp vụ, cần đối chiếu với báo cáo nhóm trước khi công bố.

## 1. Sơ đồ ERD

```mermaid
erDiagram
    Roles ||--o{ Users : "RoleID"
    Users ||--o{ PurchaseOrders : "CreatedBy"
    Users ||--o{ PurchaseOrders : "ApprovedBy"
    Users ||--o{ Payments : "CreatedBy"
    Suppliers ||--o{ PurchaseOrders : "SupplierID"
    Suppliers ||--o{ Payments : "SupplierID"
    Suppliers ||--o{ SupplierDebts : "SupplierID"
    PurchaseOrders ||--o{ PurchaseOrderDetails : "OrderID"
    Products ||--o{ PurchaseOrderDetails : "ProductID"
    Payments ||--o{ PaymentDetails : "PaymentID"
    PurchaseOrders ||--o{ PaymentDetails : "OrderID"
    PurchaseOrders ||..o{ SupplierDebts : "OrderID (không có khóa ngoại)"

    Roles { int RoleID PK
            string RoleName }
    Users { int UserID PK
            string Username
            string Password
            string Email
            int RoleID FK }
    Suppliers { int SupplierID PK
            string SupplierName
            string TaxCode
            string Address
            string Phone }
    Products { int ProductID PK
            string ProductName
            string Unit
            int StockQuantity }
    PurchaseOrders { int OrderID PK
            int SupplierID FK
            datetime OrderDate
            datetime DueDate
            string Status
            decimal PaidAmount
            decimal TotalAmount "cột tính toán"
            int CreatedBy FK
            int ApprovedBy FK
            datetime ApprovedDate
            string Note }
    PurchaseOrderDetails { int DetailID PK
            int OrderID FK
            int ProductID FK
            int Quantity
            decimal UnitPrice
            decimal VAT
            decimal Amount "cột tính toán" }
    Payments { int PaymentID PK
            int SupplierID FK
            datetime PaymentDate
            decimal AmountPaid
            string PaymentMethod
            int CreatedBy FK
            string VoucherNo
            string Note }
    PaymentDetails { int ID PK
            int PaymentID FK
            int OrderID FK
            decimal Amount }
    SupplierDebts { int DebtID PK
            int SupplierID FK
            int OrderID
            datetime TransactionDate
            string Type
            decimal IncreaseAmount
            decimal DecreaseAmount
            decimal Balance }
```

## 2. Từ điển dữ liệu

### Roles – Vai trò người dùng
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| RoleID | int | PK | Mã vai trò (1 = Admin, 2 = User) |
| RoleName | nvarchar(50) | | Tên vai trò |

### Users – Tài khoản
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| UserID | int | PK, tự tăng | Mã người dùng |
| Username | nvarchar(50) | NOT NULL | Tên đăng nhập |
| Password | nvarchar(255) | NOT NULL | Mật khẩu |
| Email | nvarchar(100) | | Email |
| RoleID | int | FK → Roles | Vai trò |

### Suppliers – Nhà cung cấp
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| SupplierID | int | PK, tự tăng | Mã nhà cung cấp |
| SupplierName | nvarchar(255) | | Tên nhà cung cấp |
| TaxCode | nvarchar(50) | | Mã số thuế |
| Address | nvarchar(255) | | Địa chỉ |
| Phone | nvarchar(20) | | Số điện thoại |

### Products – Sản phẩm
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ProductID | int | PK, tự tăng | Mã sản phẩm |
| ProductName | nvarchar(255) | | Tên sản phẩm |
| Unit | nvarchar(50) | | Đơn vị tính |
| StockQuantity | int | | Số lượng tồn |

### PurchaseOrders – Phiếu nhập hàng
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| OrderID | int | PK, tự tăng | Mã phiếu nhập |
| SupplierID | int | FK → Suppliers | Nhà cung cấp |
| OrderDate | datetime | | Ngày lập |
| DueDate | datetime | | Hạn thanh toán |
| Status | nvarchar(50) | CHECK: Pending / Approved / Rejected | Trạng thái duyệt |
| PaidAmount | decimal(18,2) | | Số tiền đã thanh toán |
| TotalAmount | decimal(18,2) | Cột tính toán | Tổng tiền, tính bằng hàm `fn_GetTotalOrderAmount` |
| CreatedBy | int | FK → Users | Người lập phiếu |
| ApprovedBy | int | FK → Users | Người duyệt |
| ApprovedDate | datetime | | Ngày duyệt |
| Note | nvarchar(255) | | Ghi chú |

### PurchaseOrderDetails – Chi tiết phiếu nhập
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| DetailID | int | PK, tự tăng | Mã dòng chi tiết |
| OrderID | int | FK → PurchaseOrders | Phiếu nhập |
| ProductID | int | FK → Products | Sản phẩm |
| Quantity | int | NOT NULL | Số lượng |
| UnitPrice | decimal(18,2) | NOT NULL | Đơn giá |
| VAT | decimal(5,2) | DEFAULT 0.1 | Thuế VAT (mặc định 10%) |
| Amount | decimal | Cột tính toán | Thành tiền = Quantity × UnitPrice × (1 + VAT) |

### Payments – Phiếu chi thanh toán
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| PaymentID | int | PK, tự tăng | Mã thanh toán |
| SupplierID | int | FK → Suppliers | Nhà cung cấp được trả |
| PaymentDate | datetime | | Ngày thanh toán |
| AmountPaid | decimal(18,2) | | Tổng tiền đã trả |
| PaymentMethod | nvarchar(50) | | Phương thức (Tiền mặt / Chuyển khoản) |
| CreatedBy | int | FK → Users | Người thực hiện |
| VoucherNo | nvarchar(50) | | Số chứng từ |
| Note | nvarchar(255) | | Ghi chú |

### PaymentDetails – Phân bổ thanh toán cho từng phiếu nhập
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| ID | int | PK, tự tăng | Mã dòng |
| PaymentID | int | FK → Payments | Phiếu chi |
| OrderID | int | FK → PurchaseOrders | Phiếu nhập được thanh toán |
| Amount | decimal(18,2) | | Số tiền phân bổ cho phiếu nhập này |

### SupplierDebts – Sổ công nợ nhà cung cấp
| Cột | Kiểu | Ràng buộc | Mô tả |
|---|---|---|---|
| DebtID | int | PK, tự tăng | Mã bút toán |
| SupplierID | int | FK → Suppliers | Nhà cung cấp |
| OrderID | int | (không có FK) | Phiếu nhập liên quan |
| TransactionDate | datetime | | Ngày phát sinh |
| Type | nvarchar(50) | Giá trị trong dữ liệu mẫu: Purchase / Payment | Loại giao dịch |
| IncreaseAmount | decimal(18,2) | | Nợ tăng (mua hàng) |
| DecreaseAmount | decimal(18,2) | | Nợ giảm (thanh toán) |
| Balance | decimal(18,2) | | Số dư công nợ sau giao dịch |

## 3. Các quyết định thiết kế chính

- **Một phiếu nhập trả nhiều lần, một lần trả nhiều phiếu:** quan hệ N–N giữa `Payments` và `PurchaseOrders` được tách qua bảng `PaymentDetails`.
- **Công nợ theo dạng sổ cái:** `SupplierDebts` ghi từng giao dịch tăng/giảm kèm số dư, thay vì chỉ lưu một con số nợ hiện tại.
- **Tổng tiền không lưu cứng:** `Amount` và `TotalAmount` là cột tính toán nên luôn khớp với số lượng, đơn giá, VAT.
- **Kiểm soát trạng thái bằng CHECK:** chỉ cho phép Pending, Approved, Rejected.

## 4. Điểm cần cải thiện (ghi nhận để phát triển tiếp)

1. Mật khẩu trong `Users` đang lưu dạng chữ thường → nên băm (hash) mật khẩu.
2. `SupplierDebts.OrderID` chưa có khóa ngoại tới `PurchaseOrders`.
3. Có 3 hàm tính tổng tiền: `fn_GetTotalOrderAmount` (đang dùng cho `TotalAmount`), `fn_CalculatePurchaseTotal` (trùng chức năng) và `fn_GetOrderTotal` (tham chiếu bảng `OrderDetails` không tồn tại) → nên xóa hàm thừa.
4. `PaidAmount` lưu riêng trong `PurchaseOrders` nên có thể lệch với tổng `PaymentDetails` → cần quy tắc đồng bộ hoặc tính động.
5. Hầu hết cột cho phép NULL (ví dụ `SupplierID`, `OrderDate`) và chưa có ràng buộc duy nhất cho `Username`, `TaxCode`, `VoucherNo` (việc kiểm tra trùng hiện thuộc tầng nghiệp vụ).
