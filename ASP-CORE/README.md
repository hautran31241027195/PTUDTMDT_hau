# BÀI TẬP CÁ NHÂN: PHÁT TRIỂN ỨNG DỤNG WEB VỚI ASP.NET CORE MVC

## 1. Thông tin sinh viên
- **Họ và tên:** Trần Lê Như Hậu
- **MSSV:** 31241027195
- **Môn học:** Phát triển ứng dụng Thương mại điện tử
- **Website triển khai trực tuyến:** [http://uehptudw31241027195.somee.com/](url)

---

## 2. Mục tiêu và Chức năng chính
Dự án xây dựng website **Cinema Store** hỗ trợ quản lý và đặt vé xem phim trực tuyến theo mô hình MVC với các chức năng hoàn chỉnh:
- **Xác thực người dùng:** Đăng ký, đăng nhập và quản lý tài khoản tích hợp ASP.NET Core Identity.
- **Quản lý Thể loại & Phim (CRUD):** Thêm, xem chi tiết, chỉnh sửa, xóa phim và phân loại theo từng thể loại; kiểm tra ràng buộc dữ liệu đầu vào (ngày phát hành tương lai, giá hợp lệ, xếp hạng).
- **Quản lý hình ảnh:** Upload ảnh poster từ máy tính lên thư mục `wwwroot/images`, tự động đổi tên file chống trùng lặp và hiển thị ảnh mặc định nếu không chọn ảnh.
- **Giỏ hàng (Shopping Cart):** Lưu trữ giỏ hàng bằng **Session**, hỗ trợ thêm sản phẩm, tự động cộng dồn số lượng, xóa từng sản phẩm và tính tổng tiền chính xác.
- **Thanh toán (Checkout) & Gửi Email:** Lưu thông tin hóa đơn, chi tiết đơn hàng và thông tin giao hàng trực tiếp vào cơ sở dữ liệu SQL Server; tự động gửi email xác nhận đơn hàng cho khách qua Gmail SMTP.

---

## 3. Công nghệ sử dụng
- **Framework:** ASP.NET Core 10.0 MVC
- **Ngôn ngữ lập trình:** C#, HTML5, CSS3, JavaScript
- **Giao diện (Frontend):** Bootstrap 5 (thiết kế Responsive hiển thị tốt trên máy tính và điện thoại)
- **Cơ sở dữ liệu & ORM:** Microsoft SQL Server, Entity Framework Core (Code First & Migrations)
- **Thư viện hỗ trợ:** Newtonsoft.Json (xử lý Session), System.Net.Mail (gửi Email SMTP)
- **Môi trường & Triển khai:** Visual Studio Code, Git Bash, SQL Server Management Studio (SSMS), Hosting Somee.com

---

## 4. Cấu trúc thư mục
```text
ASP-CORE/
├── README.md                                  # Tài liệu hướng dẫn và mô tả dự án
├── SourceCode/
│   └── 31241027195_TranLeNhuHau/              # Mã nguồn dự án ASP.NET Core MVC
│       ├── Controllers/                       # Xử lý điều hướng (Movies, Genres, Home)
│       ├── Data/                              # ApplicationDbContext và các file Migrations
│       ├── Extension/                         # SessionExtensions và EmailServiceNew
│       ├── Models/                            # Các lớp thực thể (Movie, Genre, HoaDon, ChiTietHoaDon, ShippingDetail)
│       ├── Validation/                        # Custom Validation Attributes
│       ├── Views/                             # Giao diện Razor Views (.cshtml)
│       ├── wwwroot/                           # Tài nguyên tĩnh (CSS, JS, thư mục images)
│       ├── appsettings.example.json           # File cấu hình mẫu (đã ẩn thông tin nhạy cảm)
│       └── Program.cs                         # Cấu hình dịch vụ, Database và Middleware
└── Report/
    ├── BaiTap_CaNhan_ASP_CORE_LMS.docx        # File báo cáo chi tiết quá trình thực hiện
    └── images/                                # Thư mục chứa toàn bộ ảnh chụp minh chứng
```

---

## 5. Hướng dẫn cấu hình và chạy dự án ở Local

### Bước 1: Cấu hình thông tin kết nối
1. Mở thư mục `SourceCode/31241027195_TranLeNhuHau`.
2. Nhân bản file `appsettings.example.json` và đổi tên thành **`appsettings.json`**.
3. Điền chuỗi kết nối SQL Server của bạn vào mục `ConnectionStrings:DefaultConnection` và thông tin Gmail App Password vào mục `Email`.

### Bước 2: Khởi tạo cơ sở dữ liệu
Mở terminal (Git Bash) tại thư mục dự án `31241027195_TranLeNhuHau` và chạy lệnh cập nhật bảng:
```bash
dotnet restore
dotnet ef database update
```

### Bước 3: Chạy ứng dụng
Khởi động máy chủ web bằng lệnh:
```bash
dotnet run --launch-profile https
```
Mở trình duyệt và truy cập vào địa chỉ `https://localhost:xxxx` hiển thị trên màn hình terminal.
