# HỆ THỐNG PHẦN MỀM KẾ TOÁN MUA HÀNG (PURCHASE ACCOUNTING SYSTEM)

## 1. Giới thiệu dự án
- **Mô tả:** Hệ thống quản lý quy trình nghiệp vụ kế toán mua hàng dành cho doanh nghiệp thương mại, xử lý khép kín từ khâu lập phiếu nhập hàng, phê duyệt chứng từ, thanh toán nhiều lần đến theo dõi và đối trừ công nợ phải trả nhà cung cấp.
- **Quy mô nhóm:** 3 thành viên (Thiết kế Cơ sở dữ liệu, Thiết kế Giao diện, Lập trình hệ thống).
- **Công nghệ & Kiến trúc:** Microsoft SQL Server, C# WinForms (.NET), mô hình kiến trúc 3 lớp (`UI` – `BLL` – `DAL`).

---

## 2. Cấu trúc kho lưu trữ (Repository Structure)
- `Database/`: Kịch bản khởi tạo cơ sở dữ liệu (`script.sql`), cấu trúc 9 bảng dữ liệu quan hệ, các ràng buộc toàn vẹn và hàm tính toán tự động.
- `Documents/`: Báo cáo phân tích thiết kế hệ thống, sơ đồ ERD, sơ đồ luồng nghiệp vụ và tài liệu dự án.
- `SourceCode/`: Mã nguồn ứng dụng C# WinForms phân tách rõ tầng giao diện (`UI`), xử lý nghiệp vụ (`BLL`) và truy xuất dữ liệu (`DAL`).

---

## 3. Phân hệ chức năng & Logic dữ liệu cốt lõi
1. **Phân quyền & Kiểm soát nội bộ (`Users`, `Roles`):**
   - Phân tách vai trò giữa **Nhân viên (`User`)** (lập phiếu mua hàng, tạo phiếu chi) và **Quản lý (`Admin`)** (phê duyệt/từ chối chứng từ), lưu vết người tạo (`CreatedBy`) và người duyệt (`ApprovedBy`).
2. **Quản lý Danh mục (`Suppliers`, `Products`):**
   - Chuẩn hóa thông tin nhà cung cấp (mã số thuế, địa chỉ, liên hệ) và quản lý số lượng tồn kho hàng hóa.
3. **Nghiệp vụ Mua hàng & Phê duyệt (`PurchaseOrders`, `PurchaseOrderDetails`):**
   - Quản lý vòng đời đơn mua hàng qua các trạng thái (`Pending` $\rightarrow$ `Approved` / `Rejected`).
   - Tự động tính thành tiền từng dòng hàng (`Amount = Quantity * UnitPrice * (1 + VAT)`) và tổng giá trị đơn hàng thông qua hàm SQL (`fn_GetTotalOrderAmount`).
4. **Thanh toán & Đối trừ công nợ (`Payments`, `PaymentDetails`, `SupplierDebts`):**
   - Tách biệt chứng từ chi tiền (`Payments`) và chi tiết phân bổ thanh toán (`PaymentDetails`), hỗ trợ thanh toán nhiều đợt cho một hóa đơn hoặc thanh toán gộp cho nhiều đơn hàng cùng lúc.
   - Ghi nhận biến động tăng/giảm công nợ phải trả (`IncreaseAmount`, `DecreaseAmount`, `Balance`) theo từng giao dịch với nhà cung cấp.

---

## 4. Vai trò & Đóng góp (Thiết kế Cơ sở dữ liệu)
- **Phân tích nghiệp vụ & Mô hình hóa dữ liệu:** Khảo sát quy trình kế toán mua hàng thực tế để thiết kế sơ đồ thực thể liên kết (ERD) và chuẩn hóa 9 bảng dữ liệu quan hệ trên SQL Server (`Users`, `Roles`, `Suppliers`, `Products`, `PurchaseOrders`, `PurchaseOrderDetails`, `Payments`, `PaymentDetails`, `SupplierDebts`).
- **Xây dựng quy tắc nghiệp vụ ở tầng dữ liệu (Data-level Business Rules):**
  - Thiết lập các ràng buộc khóa chính, khóa ngoại, giá trị mặc định (`DEFAULT`) và kiểm tra miền giá trị (`CHECK` trạng thái duyệt phiếu).
  - Xây dựng cột tính toán tự động (*Computed Columns*) cho thành tiền sau thuế VAT và hàm tự định nghĩa (*User-Defined Functions*) tính tổng giá trị đơn hàng để đảm bảo tính toàn vẹn, tránh sai lệch dữ liệu khi tính toán.
- **Tối ưu cấu trúc công nợ & thanh toán:** Thiết kế bảng trung gian `PaymentDetails` và sổ chi tiết công nợ `SupplierDebts` giúp truy vết chính xác lịch sử thanh toán từng phần và số dư nợ theo thời gian.
- **Phối hợp liên nhóm (DB – UI – Dev):** Bàn giao từ điển dữ liệu (Data Dictionary), cung cấp kịch bản dữ liệu mẫu (Sample Data) và phối hợp với thành viên UI/Dev để ánh xạ dữ liệu và kiểm thử luồng nghiệp vụ.
