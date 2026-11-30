# HIEU CINEMA — ASP.NET Core MVC

Website cửa hàng phim trực tuyến phục vụ bài tập cá nhân môn Phát triển ứng dụng thương mại điện tử tại UEH. Source code nằm trong `SourceCode/`; báo cáo và ảnh minh chứng được lưu trong `Report/`.

## Công nghệ

- ASP.NET Core MVC trên .NET 10
- Entity Framework Core và SQL Server (cơ sở dữ liệu triển khai trên Somee)
- ASP.NET Core Identity, Session, Razor Tag Helpers
- HTML, CSS, JavaScript và Bootstrap/jQuery validation đi kèm project

## Chức năng

- Quản lý phim và thể loại (CRUD), kiểm tra dữ liệu và tải ảnh sản phẩm
- Danh mục HIEU CINEMA với năm phim được giới thiệu và poster phim
- Giỏ hàng lưu bằng Session, tính tổng tiền và xóa sản phẩm
- Checkout, lưu thông tin đơn hàng/giao nhận và gửi email xác nhận
- Đăng ký/đăng nhập bằng Identity

Dữ liệu sản phẩm và thể loại được lưu ở SQL Server; repository không kèm cơ sở dữ liệu hoặc thông tin đăng nhập. Nội dung catalog phục vụ bài tập, không chứa dữ liệu thanh toán thật.

## Cấu trúc

```text
ASP-CORE/
├── README.md
├── SourceCode/              # Mã nguồn MVC, migrations và wwwroot
│   ├── appsettings.example.json
│   └── .gitignore
└── Report/
    ├── BaiTap_CaNhan_ASP_CORE_LMS.docx
    └── images/              # Ảnh chụp terminal
```

## Cấu hình database và email

Cài .NET 10 SDK và chuẩn bị SQL Server có thể truy cập (chẳng hạn database trên Somee). Sao chép `SourceCode/appsettings.example.json` thành `SourceCode/appsettings.Development.json` trên máy cá nhân, rồi thay placeholder bằng connection string và thông tin email của bạn. Các file cấu hình `appsettings*.json` thật, database local, `bin/obj` và output publish bị loại khỏi Git.

Có thể lưu cấu hình bằng User Secrets thay cho file local:

```bash
cd ASP-CORE/SourceCode
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-sql-server-connection-string>"
dotnet user-secrets set "Email:Address" "<your-sender-email>"
dotnet user-secrets set "Email:AppPassword" "<your-gmail-app-password>"
```

Trên hosting, cấu hình cùng các key trong môi trường chạy. Không đưa mật khẩu hoặc giá trị thật lên GitHub.

## Khôi phục package và chạy

```bash
cd ASP-CORE/SourceCode
dotnet restore
dotnet build
dotnet run
```

Mở URL localhost được in trong terminal; route mặc định là danh sách phim. Các migration hiện có nằm trong `SourceCode/Migrations/`. Khi kết nối database đã có schema tương ứng, không cần tạo migration mới.

## Báo cáo và website

Báo cáo Word nằm tại [`Report/BaiTap_CaNhan_ASP_CORE_LMS.docx`](Report/BaiTap_CaNhan_ASP_CORE_LMS.docx). Ảnh rời trong `Report/images/`; các ảnh minh chứng khác được nhúng trong báo cáo.

Báo cáo ghi nhận website Somee tại [uehptudw31241027692.somee.com](http://uehptudw31241027692.somee.com/). Kiểm tra ngày 30/11/2026 cho thấy URL phản hồi HTTP 200 nhưng đang hiển thị HAT Cinema, chưa phải phiên bản HIEU CINEMA trong source này. Vì vậy bản source hiện tại chỉ được xác nhận chạy local; cần publish lại lên Somee để cập nhật website.

Repository: https://github.com/Hieuthuba120306/JavaScript-Labs

Thư mục ASP-CORE: https://github.com/Hieuthuba120306/JavaScript-Labs/tree/main/ASP-CORE
