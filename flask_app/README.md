# VRP Fruit Store - Hệ thống Bán Hàng & Tối Ưu Giao Hàng

Hệ thống web bán trái cây kết hợp tối ưu tuyến đường giao hàng sử dụng OR-Tools VRP (Vehicle Routing Problem).

## 📋 Tính năng

### 🛒 Giao diện Khách hàng
- Xem danh sách sản phẩm (trái cây)
- Thêm sản phẩm vào giỏ hàng với số lượng tùy chọn
- Thanh toán và nhập thông tin giao hàng
- **Chọn vị trí giao hàng trên bản đồ** (khu vực Ninh Kiều, Cần Thơ)
- Theo dõi trạng thái đơn hàng

### 👨‍💼 Giao diện Admin
- Dashboard thống kê tổng quan
- Quản lý sản phẩm, đơn hàng, khách hàng, tài xế
- **Tối ưu tuyến giao hàng** bằng OR-Tools:
  - Giảm thiểu tổng quãng đường
  - Đảm bảo ràng buộc sức chứa xe
  - Đảm bảo time window (ready time, due date)
  - Tự động phân công tài xế cho từng tuyến
- Xem bản đồ tất cả các tuyến giao hàng
- Lưu kết quả tối ưu vào database

### 🚚 Giao diện Tài xế
- Xem danh sách tuyến được phân công
- Xem bản đồ tuyến đường chi tiết
- Danh sách điểm giao hàng theo thứ tự
- **Cập nhật trạng thái giao hàng** realtime:
  - Đánh dấu từng điểm đã giao
  - Tự động cập nhật tiến độ tuyến
  - Hiển thị thời gian giao thực tế

## 🏗️ Kiến trúc hệ thống

```
flask_app/
├── app.py                 # Flask application chính
├── models.py              # SQLAlchemy ORM models
├── routes.py              # Routes cho auth, user, admin, driver, api
├── vrp_solver.py          # Module tích hợp OR-Tools
├── config.py              # Cấu hình database, app
├── schema.sql             # Schema MySQL
├── seed_data.sql          # Dữ liệu mẫu
├── requirements.txt       # Python dependencies
├── .env.example           # File cấu hình mẫu
├── templates/             # Jinja2 templates
│   ├── base.html
│   ├── auth/
│   │   ├── login.html
│   │   └── register.html
│   ├── user/
│   │   ├── index.html         # Trang chủ - danh sách sản phẩm
│   │   ├── cart.html          # Giỏ hàng
│   │   ├── checkout.html      # Thanh toán + chọn vị trí
│   │   └── order_success.html
│   ├── admin/
│   │   ├── dashboard.html     # Thống kê
│   │   ├── products.html
│   │   ├── orders.html
│   │   ├── drivers.html
│   │   ├── routes.html        # Quản lý tuyến
│   │   └── optimize.html      # Tối ưu OR-Tools
│   └── driver/
│       ├── dashboard.html     # Danh sách tuyến
│       └── route_detail.html  # Chi tiết + bản đồ
└── static/
    ├── css/
    └── js/
```

## 📊 Database Schema

### Các bảng chính:
- **USER**: Tài khoản đăng nhập (admin, customer, driver)
- **NGUOI_DUNG**: Thông tin khách hàng (MaND, TenND, Lat, Lon, ...)
- **TAI_XE**: Thông tin tài xế (MaTX, BienSoXe, SucChua, ...)
- **SAN_PHAM**: Sản phẩm (MaSP, TenSP, DonGia, TonKho, ...)
- **DON_HANG**: Đơn hàng (MaDH, Lat, Lon, READY_TIME, DUE_DATE, SERVICE_TIME, ...)
- **CTHD**: Chi tiết đơn hàng
- **VAN_CHUYEN**: Tuyến vận chuyển (lưu RouteData từ OR-Tools)
- **CTVC**: Chi tiết phân công tài xế cho tuyến
- **DONHANG_CTVC**: Liên kết đơn hàng với tuyến (ThuTu, TrangThai giao hàng)

## 🚀 Cài đặt

### 1. Cài đặt MySQL

Tải và cài đặt MySQL Server từ: https://dev.mysql.com/downloads/mysql/

### 2. Tạo Database

```bash
# Đăng nhập MySQL
mysql -u root -p

# Chạy schema
mysql -u root -p < schema.sql

# Import dữ liệu mẫu
mysql -u root -p vrp_system < seed_data.sql
```

### 3. Cài đặt Python Dependencies

```bash
cd flask_app
pip install -r requirements.txt
```

### 4. Cấu hình

Tạo file `.env` từ `.env.example`:

```bash
cp .env.example .env
```

Chỉnh sửa `.env`:
```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password_here
MYSQL_DB=vrp_system
SECRET_KEY=your-secret-key-here
```

### 5. Chạy ứng dụng

```bash
python app.py
```

Truy cập: http://localhost:5000

## 👤 Tài khoản Demo

| Username   | Password    | Role     |
|------------|-------------|----------|
| admin      | password123 | Admin    |
| driver1    | password123 | Driver   |
| driver2    | password123 | Driver   |
| driver3    | password123 | Driver   |
| customer1  | password123 | Customer |
| customer2  | password123 | Customer |

## 🔧 Cách sử dụng

### Quy trình mua hàng (Customer)
1. Truy cập trang chủ, xem sản phẩm
2. Thêm sản phẩm vào giỏ hàng (chọn số lượng kg)
3. Vào giỏ hàng, điều chỉnh số lượng
4. Click "Thanh toán"
5. Nhập thông tin (tên, SĐT, địa chỉ)
6. **Chọn vị trí chính xác trên bản đồ** (trong khu vực Ninh Kiều)
7. Xác nhận đặt hàng
8. Đơn hàng chuyển sang trạng thái "pending"

### Quy trình tối ưu và giao hàng (Admin)
1. Đăng nhập admin
2. Vào "Tối ưu tuyến"
3. Xem danh sách đơn hàng pending và vị trí trên bản đồ
4. Click "Bắt đầu tối ưu"
5. Hệ thống dùng **OR-Tools** để:
   - Tính toán tuyến tối ưu
   - Phân chia đơn hàng cho các xe
   - Tự động phân công tài xế
   - Lưu kết quả vào database
6. Vào "Tuyến đường" để xem tất cả các tuyến đã tạo
7. Đơn hàng chuyển sang "assigned"

### Quy trình giao hàng (Driver)
1. Đăng nhập tài xế
2. Xem danh sách tuyến được giao
3. Click "Xem chi tiết" một tuyến
4. Xem bản đồ với:
   - Depot (điểm xuất phát)
   - Các điểm giao hàng theo thứ tự
   - Đường đi nối các điểm
5. Giao hàng theo thứ tự, click "Xác nhận đã giao" cho từng điểm
6. Trạng thái đơn hàng tự động cập nhật lên "delivered"
7. Tiến độ tuyến được cập nhật realtime

## 🔬 OR-Tools VRP Configuration

### Ràng buộc:
- **Vehicle Capacity**: 100 kg/xe (có thể điều chỉnh)
- **Time Windows**: READY_TIME và DUE_DATE cho mỗi đơn hàng
- **Service Time**: Thời gian phục vụ tại mỗi điểm (mặc định 20 phút)
- **Depot**: Điểm xuất phát và kết thúc tại DHCT (10.030874, 105.768299)

### Thuật toán:
- First Solution Strategy: PATH_CHEAPEST_ARC
- Local Search: GUIDED_LOCAL_SEARCH
- Time Limit: 30 giây

### Kết quả lưu vào:
- Bảng `VAN_CHUYEN`: Thông tin tuyến (TongQuangDuong, TongHang, RouteData JSON)
- Bảng `CTVC`: Phân công tài xế
- Bảng `DONHANG_CTVC`: Thứ tự điểm giao trong tuyến

## 📦 Dữ liệu mẫu

### Sản phẩm:
- Táo Mỹ (45,000đ/kg)
- Xoài Cát Hòa Lộc (60,000đ/kg)
- Cam Sành (35,000đ/kg)
- Nho Xanh Úc (120,000đ/kg)
- Dưa Hấu (15,000đ/kg)
- Sầu Riêng Ri6 (180,000đ/kg)
- Và nhiều loại khác...

### Khách hàng:
- 17 khách hàng mẫu (KH_1 đến KH_17)
- Tất cả trong khu vực Ninh Kiều, Cần Thơ
- Có tọa độ GPS chính xác

## 🛠️ Công nghệ sử dụng

- **Backend**: Python 3.8+, Flask 3.0
- **Database**: MySQL 8.0+ với InnoDB
- **ORM**: SQLAlchemy
- **VRP Solver**: Google OR-Tools
- **Frontend**: HTML5, Bootstrap 5.3, JavaScript
- **Maps**: Leaflet.js + OpenStreetMap
- **Icons**: Font Awesome 6.4

## 📝 Ghi chú

### Giới hạn khu vực:
- Chỉ hỗ trợ khu vực **Ninh Kiều, Cần Thơ**
- Bounds: (10.015, 105.755) đến (10.045, 105.785)
- Khi chọn địa chỉ ngoài khu vực sẽ có cảnh báo

### Tính năng nâng cao (có thể mở rộng):
- [ ] SMS/Email thông báo trạng thái đơn hàng
- [ ] Tích hợp thanh toán online
- [ ] Tracking realtime vị trí tài xế
- [ ] Export báo cáo Excel/PDF
- [ ] API RESTful cho mobile app
- [ ] Multi-depot support
- [ ] Dynamic routing (thêm đơn trong ngày)

## 🤝 Đóng góp

Dự án được phát triển cho mục đích học tập và nghiên cứu về Vehicle Routing Problem.

## 📞 Liên hệ

- GitHub: [Your Repository]
- Email: [Your Email]

---

**© 2025 VRP Fruit Store - Powered by OR-Tools & Flask**
