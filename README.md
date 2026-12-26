# Website bán giày (PHP + MySQL/MariaDB)

Trang bán giày viết bằng PHP thuần: xem sản phẩm, đăng ký, đăng nhập, giỏ hàng, đặt hàng và trang quản trị. Không cần Composer hay bước build.

## Yêu cầu

- PHP có extension `mysqli` (đã thử với PHP 8.3)
- MariaDB hoặc MySQL (đã thử với MariaDB)

Cách cài nhanh:

- **Ubuntu/Debian:** `sudo apt install php-cli php-mysql mariadb-server`
- **Windows/macOS:** cài [XAMPP](https://www.apachefriends.org/)

## 1. Cấu hình máy chủ database

Thêm vào file cấu hình rồi **khởi động lại** database:

- Ubuntu/Debian: tạo file `/etc/mysql/mariadb.conf.d/99-shop.cnf`, sau đó chạy `sudo systemctl restart mariadb`
- XAMPP: sửa `my.ini` (Windows) hoặc `my.cnf` (macOS), tìm mục `[mysqld]`, rồi restart MySQL trong XAMPP Control Panel

```ini
[mysqld]
sql_mode=""
lower_case_table_names=1
```

- `sql_mode=""`: tắt chế độ strict. Nếu bật, đăng ký tài khoản sẽ lỗi vì code không điền cột `GHICHU`.
- `lower_case_table_names=1`: code gọi tên bảng lúc hoa, lúc thường. Trên Linux, thiếu dòng này sẽ lỗi "Table doesn't exist". Phải đặt **trước khi** import dữ liệu. Với MySQL 8, chỉ đặt được lúc khởi tạo database server.

## 2. Tạo database và nạp dữ liệu

> **Lưu ý:** `csdl/qlbangiay.sql` đang dư một dấu phẩy ở **dòng 249** (cuối phần dữ liệu bảng `nhanvien`). Nếu import nguyên file, quá trình sẽ dừng giữa chừng: thiếu khóa chính, thiếu tự tăng ID và không có tài khoản quản trị. Hãy làm theo một trong hai cách dưới đây.

Không dùng `csdl/csdl.php` và `csdl/taobang.php`: `csdl.php` trỏ tới một máy chủ online cũ, còn `taobang.php` nạp nguyên file SQL đang lỗi.

### Cách A: dòng lệnh (Linux)

Mở MariaDB bằng `sudo mariadb`, rồi chạy:

```sql
CREATE DATABASE qlbangiay CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER 'shop'@'localhost' IDENTIFIED BY 'shop';
GRANT ALL ON qlbangiay.* TO 'shop'@'localhost';
```

Thoát bằng `exit`. Sau đó, tại thư mục dự án, nạp dữ liệu (lệnh `sed` sửa dấu phẩy khi nạp, không đổi file gốc):

```bash
sed '249s/),/);/' csdl/qlbangiay.sql | mariadb -u shop -pshop qlbangiay
```

### Cách B: phpMyAdmin (XAMPP)

1. Mở file `csdl/qlbangiay.sql`, đổi dấu `,` cuối dòng 249 thành `;` rồi lưu.
2. Vào <http://localhost/phpmyadmin>, tạo database `qlbangiay` với collation `utf8_unicode_ci`.
3. Chọn database vừa tạo → **Import** → chọn file `csdl/qlbangiay.sql`.

## 3. Sửa thông tin kết nối

File `connect.php` đang trỏ tới một máy chủ online cũ. Sửa 4 dòng sau cho khớp với máy bạn:

```php
$servername = "localhost";
$username = "shop";
$password = "shop";
$dbname = "qlbangiay";
```

Với XAMPP mặc định: `$username = "root"` và `$password = ""`.

Tài khoản `shop`/`shop` chỉ dùng để chạy thử trên máy cá nhân. Đừng commit mật khẩu thật.

## 4. Chạy app

### Dùng PHP built-in server

Tại thư mục dự án:

```bash
php -d output_buffering=4096 -S localhost:8000
```

Mở <http://localhost:8000>.

Cần giữ tùy chọn `output_buffering`, nếu không đăng nhập, đăng xuất và các bước chuyển trang sẽ lỗi "headers already sent".

### Dùng XAMPP

1. Chép thư mục dự án vào `htdocs`, ví dụ `htdocs/shoes`.
2. Bật **Apache** và **MySQL**.
3. Mở <http://localhost/shoes>.

Nếu gặp lỗi "headers already sent", đặt `output_buffering=4096` trong `php.ini` rồi restart Apache.

## Tài khoản

| Vai trò | Địa chỉ | Đăng nhập |
|---|---|---|
| Khách hàng | `/reg.php` để đăng ký, `/login.php` để đăng nhập | Tự đăng ký. Mật khẩu từ 6 ký tự, có chữ hoa, chữ thường và số |
| Quản trị | `/quantri.php` | Mã đăng nhập `1`, mật khẩu `1` |

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `Connection refused`, `Access denied` | Kiểm tra database đã chạy chưa và thông tin trong `connect.php` |
| `Table ... doesn't exist` | Đặt `lower_case_table_names=1` (bước 1) rồi tạo lại database |
| `Field 'GHICHU' doesn't have a default value` | Đặt `sql_mode=""` (bước 1) |
| Không đăng nhập được trang quản trị | Import bị dừng ở dòng 249: xóa database và làm lại bước 2 |
| Không tải được ảnh sản phẩm lên | Cấp quyền ghi cho thư mục `img/product/` |

Khi thêm mặt hàng, hai ô **Nhà cung cấp** và **Loại hàng** phải chọn từ danh sách gợi ý (giá trị là mã số). Để trống hoặc gõ tên sẽ bị lỗi.
