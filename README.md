# Phần mềm kế toán mua hàng (Purchase Accounting System)

Ứng dụng desktop quản lý quy trình kế toán mua hàng của doanh nghiệp thương mại: từ **lập phiếu nhập, phê duyệt chứng từ, thanh toán nhiều lần** đến **theo dõi và đối trừ công nợ phải trả nhà cung cấp**.

- **Loại dự án:** Bài tập lớn, Nhóm 3 thành viên
- **Thời gian:** 03/2026 – 05/2026
- **Công nghệ:** Microsoft SQL Server, C# WinForms (.NET), kiến trúc 4 lớp `UI` – `BLL` – `DAL` – `DTO`

---

## 1. Bài toán

Làm kế toán mua hàng thủ công thường gặp các vấn đề:
- Thất lạc chứng từ, sai sót khi nhập liệu và tính tiền.
- Khó theo dõi công nợ từng nhà cung cấp.
- Thanh toán không gắn rõ với phiếu nhập nào, nhất là khi trả nhiều đợt.

Dự án giải quyết bằng một quy trình khép kín, có phân quyền và kiểm soát trạng thái chứng từ.

## 2. Quy trình nghiệp vụ

```mermaid
flowchart LR
    A[Đăng nhập] --> B[Lập phiếu nhập]
    B --> C{Admin duyệt}
    C -- Từ chối --> R[Rejected]
    C -- Duyệt --> D[Approved, phát sinh công nợ]
    D --> E[Thanh toán một hoặc nhiều phiếu]
    E --> F[Cập nhật công nợ]
    F --> G[Báo cáo nhập hàng]
```

| Vai trò | Quyền chính |
|---|---|
| **User** (nhân viên) | Lập phiếu nhập; xem và tìm phiếu do mình tạo; xem nhà cung cấp, sản phẩm |
| **Admin** (quản lý) | Duyệt hoặc từ chối phiếu; quản lý nhà cung cấp, sản phẩm; thanh toán công nợ; xem báo cáo |

## 3. Chức năng chính

1. **Phân quyền và kiểm soát nội bộ** (`Users`, `Roles`): tách vai trò User và Admin, lưu vết người lập (`CreatedBy`) và người duyệt (`ApprovedBy`).
2. **Quản lý danh mục** (`Suppliers`, `Products`): thông tin nhà cung cấp (mã số thuế, địa chỉ, liên hệ) và số lượng tồn sản phẩm.
3. **Mua hàng và phê duyệt** (`PurchaseOrders`, `PurchaseOrderDetails`):
   - Vòng đời phiếu: `Pending` → `Approved` / `Rejected`.
   - Thành tiền mỗi dòng tính tự động: `Amount = Quantity × UnitPrice × (1 + VAT)`, VAT mặc định 10%.
   - Tổng tiền phiếu tính qua hàm SQL `fn_GetTotalOrderAmount`.
4. **Thanh toán và công nợ** (`Payments`, `PaymentDetails`, `SupplierDebts`):
   - Tách chứng từ chi tiền (`Payments`) và phân bổ cho từng phiếu nhập (`PaymentDetails`): một phiếu nhập trả nhiều đợt, một lần chi trả cho nhiều phiếu.
   - Sổ công nợ ghi nhận tăng/giảm và số dư (`IncreaseAmount`, `DecreaseAmount`, `Balance`) theo từng giao dịch.
5. **Báo cáo nhập hàng:** lọc theo nhà cung cấp, sản phẩm, thời gian; hiển thị tổng số phiếu, tổng tiền hàng, số đã thanh toán, số còn nợ.

## 4. Cấu trúc kho lưu trữ

```
├── Database/       Script khởi tạo CSDL (script.sql): 9 bảng, khóa ngoại, ràng buộc, hàm tính toán, dữ liệu mẫu
├── Documents/      Báo cáo bài tập lớn và tài liệu phân tích
│   ├── database.md                   ERD và từ điển dữ liệu
│   ├── business-rules.md             Quy tắc nghiệp vụ
│   └── process-and-user-stories.md   Quy trình, Use Case, User Story
├── SourceCode/     Mã nguồn C# WinForms (UI, BLL, DAL, DTO)
└── Screenshots/    Ảnh giao diện
```


## 5. Đóng góp cá nhân (Thiết kế cơ sở dữ liệu)

- **Phân tích và mô hình hóa dữ liệu:** phân tích quy trình mua hàng – thanh toán – công nợ để thiết kế ERD và 9 bảng quan hệ trên SQL Server (`Users`, `Roles`, `Suppliers`, `Products`, `PurchaseOrders`, `PurchaseOrderDetails`, `Payments`, `PaymentDetails`, `SupplierDebts`) với 11 khóa ngoại.
- **Quy tắc nghiệp vụ ở tầng dữ liệu:** thiết lập khóa chính, khóa ngoại, giá trị mặc định (VAT 10%), ràng buộc `CHECK` cho trạng thái phiếu; xây dựng cột tính toán cho thành tiền và tổng tiền phiếu, kèm hàm SQL tính tổng đơn hàng để số liệu luôn khớp với chi tiết.
- **Thanh toán và công nợ:** thiết kế bảng trung gian `PaymentDetails` và sổ `SupplierDebts` để truy vết thanh toán từng phần và số dư nợ theo thời gian.
- **Phối hợp trong nhóm:** soạn dữ liệu mẫu và [từ điển dữ liệu] cho thành viên giao diện và lập trình; phối hợp kiểm thử luồng nghiệp vụ.
- **Tài liệu phân tích bổ sung:** soạn lại [ERD và từ điển dữ liệu](Documents/database.md), [19 quy tắc nghiệp vụ](Documents/business-rules.md), [flowchart, use case và 8 user story](Documents/process-and-user-stories.md) từ báo cáo và CSDL của dự án.

## 6. Cài đặt và chạy

**Yêu cầu:** Windows, Visual Studio (có .NET desktop), SQL Server và SQL Server Management Studio.

1. Mở SSMS, chạy `Database/script.sql` để tạo cơ sở dữ liệu cùng dữ liệu mẫu.
2. Mở solution trong `SourceCode/` bằng Visual Studio.
3. Cập nhật chuỗi kết nối tới SQL Server của bạn trong lớp `DAL`.
4. Build và chạy. Tài khoản đăng nhập mẫu nằm trong bảng `Users` (chỉ dùng cho demo).

## 7. Hạn chế và hướng phát triển

- Mật khẩu trong dữ liệu mẫu đang lưu dạng văn bản thường → cần băm (hash) mật khẩu.
- `SupplierDebts.OrderID` chưa có khóa ngoại tới `PurchaseOrders`.
- Trong script còn hàm dư (`fn_CalculatePurchaseTotal`, `fn_GetOrderTotal`) cần dọn.
- `PaidAmount` lưu riêng trong phiếu nhập, cần cơ chế đồng bộ với `PaymentDetails`.
- Hướng phát triển: xuất báo cáo Excel/PDF, thêm quản lý người dùng, lưu lý do từ chối phiếu, phiên bản web.

