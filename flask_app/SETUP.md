# 🚀 HƯỚNG DẪN CÀI ĐẶT NHANH

## Bước 1: Cài đặt MySQL

1. Tải MySQL từ: https://dev.mysql.com/downloads/mysql/
2. Cài đặt và nhớ mật khẩu root
3. Khởi động MySQL service:
   ```powershell
   net start MySQL80
   ```

## Bước 2: Tạo Database

Mở PowerShell và chạy:

```powershell
# Di chuyển vào thư mục flask_app
cd "d:\InformationSystem\Business Intelligence\code\flask_app"

# Chạy MySQL command line
mysql -u root -p

# Trong MySQL console, chạy:
source schema.sql
source seed_data.sql
exit
```

Hoặc sử dụng lệnh trực tiếp:

```powershell
mysql -u root -p < schema.sql
mysql -u root -p vrp_system < seed_data.sql
```

## Bước 3: Cài đặt Python Dependencies

```powershell
# Tạo virtual environment (khuyến nghị)
python -m venv venv

# Kích hoạt virtual environment
.\venv\Scripts\Activate.ps1

# Cài đặt packages
pip install -r requirements.txt
```

## Bước 4: Cấu hình

Tạo file `.env`:

```powershell
Copy-Item .env.example .env
```

Mở file `.env` và chỉnh sửa:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=YOUR_MYSQL_PASSWORD_HERE
MYSQL_DB=vrp_system
SECRET_KEY=your-random-secret-key-here
```

## Bước 5: Chạy ứng dụng

```powershell
python app.py
```

Mở trình duyệt và truy cập: **http://localhost:5000**

## ✅ Kiểm tra cài đặt

### Kiểm tra MySQL:
```sql
mysql -u root -p vrp_system -e "SELECT COUNT(*) FROM SAN_PHAM;"
```
Kết quả nên là 10 sản phẩm.

### Kiểm tra Python packages:
```powershell
pip list | findstr -i "flask ortools pymysql"
```

## 🔧 Khắc phục lỗi thường gặp

### Lỗi: Access denied for user 'root'@'localhost'
- Kiểm tra lại mật khẩu MySQL trong file `.env`
- Đảm bảo MySQL service đang chạy

### Lỗi: No module named 'flask'
- Kích hoạt lại virtual environment: `.\venv\Scripts\Activate.ps1`
- Cài lại packages: `pip install -r requirements.txt`

### Lỗi: Can't connect to MySQL server
- Kiểm tra MySQL service: `net start MySQL80`
- Kiểm tra port 3306 có đang sử dụng

### Lỗi: ortools not found
- Cài đặt riêng: `pip install ortools==9.8.3296`
- Nếu lỗi, thử version mới hơn: `pip install ortools`

## 📋 Checklist cài đặt

- [ ] MySQL đã cài đặt và đang chạy
- [ ] Database `vrp_system` đã được tạo
- [ ] Dữ liệu mẫu đã được import
- [ ] Python 3.8+ đã cài đặt
- [ ] Virtual environment đã được tạo và kích hoạt
- [ ] Tất cả packages trong requirements.txt đã được cài
- [ ] File .env đã được tạo và cấu hình đúng
- [ ] App chạy được và truy cập http://localhost:5000 thành công

## 🎯 Bắt đầu sử dụng

1. Truy cập: http://localhost:5000
2. Đăng nhập với:
   - **Admin**: username: `admin`, password: `password123`
   - **Driver**: username: `driver1`, password: `password123`
   - **Customer**: username: `customer1`, password: `password123`

3. Hoặc đăng ký tài khoản mới

## 📞 Cần hỗ trợ?

Nếu gặp vấn đề, kiểm tra:
1. Log trong terminal khi chạy `python app.py`
2. MySQL error log
3. Đảm bảo tất cả bước trên đã thực hiện đúng

---

**Chúc bạn sử dụng thành công! 🎉**
