# IconDenim - Website Bán Quần áo thời trang

## 📝 Mô tả
IconDenim là website bán quần áo thời trang trực tuyến được xây dựng bằng React. Dự án bao gồm đầy đủ tính năng cho cả người dùng và quản trị viên, với giao diện thân thiện và trải nghiệm mua sắp mượt mà.

## 🛠️ Công nghệ sử dụng
- Frontend: 
  - React + Vite
  - Redux Toolkit
  - TailwindCSS
  - React Router DOM
  - Axios
  - React Icons
  - React Toastify
  - Chart.js
  
- Backend:
  - Node.js
  - Express
  - MongoDB
  - Mongoose
  - JWT
  - Nodemailer
  - Cloudinary
  - PayOS
  - Socket.io

## ✨ Tính năng chính

### 👤 Tính năng dành cho khách hàng

#### 🔐 Xác thực & Tài khoản
- **Đăng ký tài khoản**: Đăng ký mới với email và mật khẩu
- **Đăng nhập**: Đăng nhập bằng email/password hoặc đăng nhập với Google OAuth
- **Quên mật khẩu**: Khôi phục mật khẩu qua email
- **Quản lý thông tin cá nhân**: Cập nhật họ tên, số điện thoại, ngày sinh
- **Quản lý địa chỉ**: Thêm, sửa, xóa nhiều địa chỉ giao hàng

#### 🛍️ Mua sắm sản phẩm
- **Trang chủ**: Hiển thị sản phẩm nổi bật, banner khuyến mãi, danh mục sản phẩm
- **Danh sách sản phẩm**: Xem tất cả sản phẩm với phân trang và lọc
- **Sản phẩm theo giới tính**: 
  - Sản phẩm Nam (`/male`)
  - Sản phẩm Nữ (`/female`)
- **Bộ sưu tập đặc biệt**:
  - Sản phẩm giảm giá (`/sale`, `/sale-tet`)
  - Sản phẩm mới (`/new-arrivals`)
  - Bộ sưu tập Tết (`/tet-collection`)
- **Chi tiết sản phẩm**: 
  - Xem hình ảnh chi tiết, mô tả, giá
  - Chọn size và màu sắc
  - Xem tồn kho theo size/màu
  - Đọc đánh giá và xếp hạng từ khách hàng khác
  - Thêm vào giỏ hàng hoặc yêu thích
- **Tìm kiếm**: Tìm kiếm sản phẩm theo tên, danh mục
- **Lọc sản phẩm**: Lọc theo giá, danh mục, size, màu sắc
- **Sắp xếp**: Sắp xếp theo giá, ngày thêm, độ phổ biến

#### 🛒 Giỏ hàng & Thanh toán
- **Quản lý giỏ hàng**: 
  - Thêm, xóa, cập nhật số lượng sản phẩm
  - Chọn size và màu khi thêm vào giỏ
  - Xem tổng tiền và số lượng sản phẩm
- **Thanh toán**: 
  - Tích hợp PayOS để thanh toán trực tuyến
  - Chọn địa chỉ giao hàng
  - Áp dụng mã giảm giá
  - Chọn hình thức thanh toán (COD, Online)
  - Xem chi tiết đơn hàng trước khi đặt
- **Xác nhận thanh toán**: Trang xác nhận sau khi thanh toán thành công

#### 📦 Quản lý đơn hàng
- **Danh sách đơn hàng**: Xem tất cả đơn hàng của mình
- **Chi tiết đơn hàng**: 
  - Xem thông tin đơn hàng, sản phẩm, giá
  - Theo dõi trạng thái đơn hàng (Đã đặt, Đang xử lý, Đang giao, Đã giao, Đã hủy)
  - Hủy đơn hàng (nếu chưa xử lý)
- **Lịch sử mua hàng**: Xem lại các đơn hàng đã hoàn thành

#### ❤️ Yêu thích & Khuyến mãi
- **Danh sách yêu thích**: Lưu sản phẩm yêu thích để mua sau
- **Mã giảm giá**: 
  - Xem danh sách mã giảm giá khả dụng
  - Áp dụng mã khi thanh toán
- **Khuyến mãi**: Xem các chương trình khuyến mãi đang diễn ra

#### 💬 Tương tác & Hỗ trợ
- **Đánh giá sản phẩm**: 
  - Viết đánh giá và xếp hạng sao cho sản phẩm đã mua
  - Xem đánh giá của khách hàng khác
- **Chat AI**: Tư vấn tự động với AI (Google Generative AI)
- **Tin tức**: 
  - Xem tin tức về thời trang
  - Đọc chi tiết bài viết
- **Hỗ trợ**: 
  - Trang liên hệ
  - FAQ (Câu hỏi thường gặp)
  - Hướng dẫn chọn size
- **Chính sách**: 
  - Chính sách thanh toán
  - Chính sách vận chuyển
  - Chính sách đổi trả

#### 🔔 Thông báo
- **Thông báo hệ thống**: Nhận thông báo về đơn hàng, khuyến mãi
- **Thông báo realtime**: Sử dụng Socket.io cho thông báo tức thời

#### 📱 Combo sản phẩm
- **Trang combo**: Xem các combo sản phẩm với giá ưu đãi

### 👨‍💼 Tính năng dành cho quản trị viên

#### 📊 Dashboard
- **Tổng quan hệ thống**: 
  - Thống kê doanh thu, đơn hàng, khách hàng, sản phẩm
  - Biểu đồ xu hướng theo thời gian
  - Top sản phẩm bán chạy
  - Tình trạng tồn kho
- **Phân quyền**: Hệ thống phân quyền chi tiết cho các vai trò:
  - Admin (toàn quyền)
  - Customer Manager (quản lý khách hàng)
  - Product Manager (quản lý sản phẩm)
  - Order Manager (quản lý đơn hàng)
  - Coupon Manager (quản lý mã giảm giá)
  - Promotion Manager (quản lý khuyến mãi)
  - Notification Manager (quản lý thông báo)

#### 👥 Quản lý khách hàng
- **Danh sách khách hàng**: Xem tất cả khách hàng đã đăng ký
- **Chi tiết khách hàng**: Xem thông tin, địa chỉ, lịch sử mua hàng
- **Quản lý tài khoản**: Khóa/mở khóa tài khoản khách hàng

#### 📦 Quản lý sản phẩm
- **CRUD sản phẩm**: 
  - Thêm sản phẩm mới (tên, mô tả, giá, hình ảnh)
  - Sửa thông tin sản phẩm
  - Xóa sản phẩm
  - Upload hình ảnh lên Cloudinary
- **Quản lý biến thể**: 
  - Thêm nhiều màu sắc cho sản phẩm
  - Thêm nhiều size cho mỗi màu
  - Quản lý tồn kho theo size/màu
- **Phân loại sản phẩm**: 
  - Gán danh mục, giới tính
  - Đánh dấu sản phẩm nổi bật
  - Đặt giá khuyến mãi
- **Nhập hàng**: 
  - Quản lý phiếu nhập kho
  - Cập nhật tồn kho khi nhập hàng
  - Xem lịch sử nhập hàng

#### 🛒 Quản lý đơn hàng
- **Danh sách đơn hàng**: Xem tất cả đơn hàng
- **Chi tiết đơn hàng**: 
  - Xem thông tin khách hàng, sản phẩm, giá
  - Cập nhật trạng thái đơn hàng
  - Hủy đơn hàng
  - Gửi email thông báo cho khách hàng
- **Lọc và tìm kiếm**: Lọc theo trạng thái, ngày, khách hàng
- **Xuất hóa đơn**: Tạo PDF hóa đơn cho đơn hàng

#### 🎫 Quản lý mã giảm giá
- **CRUD mã giảm giá**: 
  - Tạo mã giảm giá mới
  - Thiết lập mức giảm giá (% hoặc số tiền)
  - Đặt điều kiện sử dụng (giá trị đơn hàng tối thiểu)
  - Thiết lập ngày hết hạn
  - Giới hạn số lần sử dụng
- **Quản lý người dùng mã**: Xem ai đã sử dụng mã nào

#### 🎁 Quản lý khuyến mãi
- **CRUD khuyến mãi**: 
  - Tạo chương trình khuyến mãi
  - Thiết lập sản phẩm áp dụng
  - Đặt thời gian khuyến mãi
  - Thiết lập mức giảm giá

#### 📢 Quản lý thông báo
- **Tạo thông báo**: Tạo thông báo hệ thống cho người dùng
- **Gửi thông báo**: Gửi thông báo cho tất cả hoặc nhóm khách hàng cụ thể
- **Lịch sử thông báo**: Xem các thông báo đã gửi

#### 📈 Phân tích dữ liệu (CoIUM/CoHUI)
- **Chạy phân tích CoIUM**: 
  - Phân tích dữ liệu giao dịch để tìm patterns
  - Tạo correlation map cho sản phẩm
  - Tạo gợi ý sản phẩm dựa trên correlation
- **Visualization**: 
  - 7 biểu đồ phân tích hiệu năng
  - Biểu đồ Runtime vs MinUtil (Dense & Sparse datasets)
  - Biểu đồ Memory vs MinUtil
  - Biểu đồ Scalability (Runtime & Memory vs Data Size)
  - So sánh CoIUM vs CoHUI vs COUP
  - Chất lượng Correlation patterns
- **Thống kê**: 
  - Thời gian chạy trung bình
  - Bộ nhớ sử dụng
  - Số lượng patterns tìm được

#### 💾 Backup & Restore
- **Sao lưu dữ liệu**: Tạo backup toàn bộ database
- **Khôi phục dữ liệu**: Khôi phục từ file backup
- **Quản lý backup**: Xem danh sách các backup đã tạo

#### ⚙️ Cài đặt hệ thống
- **Quản lý cài đặt**: Cấu hình các thông số hệ thống
- **Giao diện**: Toggle dark/light mode

### 🤖 Tính năng AI & Analytics

#### 💬 Chat AI
- **Tư vấn tự động**: Tích hợp Google Generative AI để tư vấn khách hàng
- **Hỏi đáp sản phẩm**: Trả lời câu hỏi về sản phẩm, chính sách
- **Đề xuất sản phẩm**: Gợi ý sản phẩm phù hợp với nhu cầu

#### 📊 CoIUM Analytics (Correlation Mining)
- **Mining Algorithms**: 
  - CoIUM algorithm để tìm patterns trong dữ liệu giao dịch
  - CoHUI algorithm (alternative)
  - COUP algorithm (alternative)
- **Correlation Analysis**: 
  - Phân tích mối quan hệ giữa các sản phẩm
  - Tạo correlation map
  - Gợi ý sản phẩm kèm theo
- **Recommendation Service**: 
  - API gợi ý sản phẩm dựa trên correlation
  - Tích hợp vào trang chi tiết sản phẩm

### 🔧 Tính năng kỹ thuật

#### 🔐 Bảo mật
- **JWT Authentication**: Xác thực bằng JSON Web Token
- **Password Hashing**: Mã hóa mật khẩu bằng bcrypt
- **Role-based Access Control**: Phân quyền chi tiết
- **CORS**: Cấu hình CORS cho API

#### 📧 Email Service
- **Nodemailer**: Gửi email thông báo
- **Email Templates**: Template cho đơn hàng, khuyến mãi, quên mật khẩu
- **Email Subscription**: Đăng ký nhận tin khuyến mãi

#### 💳 Payment Integration
- **PayOS**: Tích hợp thanh toán trực tuyến
- **Payment Callback**: Xử lý callback sau thanh toán
- **Payment Status**: Theo dõi trạng thái thanh toán

#### 📤 File Upload
- **Cloudinary**: Upload và quản lý hình ảnh trên cloud
- **Image Optimization**: Tối ưu hóa hình ảnh tự động

#### 🔄 Real-time Communication
- **Socket.io**: Thông báo real-time
- **Live Updates**: Cập nhật trạng thái đơn hàng real-time

#### 🧪 Testing
- **Unit Tests**: Vitest cho unit testing
- **Integration Tests**: Kiểm thử tích hợp
- **E2E Tests**: Playwright cho end-to-end testing
- **Test Coverage**: Báo cáo độ phủ test

#### 📱 Responsive Design
- **Mobile-first**: Thiết kế responsive cho mọi thiết bị
- **TailwindCSS**: Utility-first CSS framework
- **Theme Support**: Dark/Light mode

## 🚀 Hướng dẫn cài đặt

### Yêu cầu hệ thống
- Node.js phiên bản 18.x trở lên
- MongoDB phiên bản 6.x trở lên
- Git

### Các bước cài đặt


1. Mở Terminal 1 và chạy lệnh để cài đặt dependencies cho client ( ctrl + shift + `)
```bash
cd client
npm install
```
2. Mở Terminal 2 và chạy lệnh để cài đặt dependencies cho server ( ctrl + shift + `)
```bash
cd server
npm install
```

3. Cấu hình database
- Tạo database MongoDB mới
- Copy file `.env.example` thành `.env` trong thư mục server
- Cập nhật thông tin kết nối MongoDB trong file `.env`:
  ```
  MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?retryWrites=true&w=majority&appName=<appName> 
  ```

4. Khởi chạy ứng dụng

Chạy server:
```bash
cd server
npm run dev
```

Chạy client:
```bash
cd client
npm run dev
```

Ứng dụng sẽ chạy tại:
- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## 📁 Cấu trúc thư mục

### 🖥️ Frontend (client)
```
client/
├── public/                     # Static files
│   ├── images/                 # Hình ảnh tĩnh
│   │   └── favicon.ico        
│   │   └── index.html          # HTML template
│   │
│   ├── src/                    # Source code
│   │   ├── assets/             # Assets (images, fonts, etc.)
│   │   │
│   │   ├── components/         # Shared components
│   │   │   ├── AI/             # Components AI chat
│   │   │   ├── Products/       # Components sản phẩm
│   │   │   └── ...
│   │   │
│   │   ├── contexts/           # React contexts
│   │   │   ├── AdminThemeContext.jsx
│   │   │   └── CustomerThemeContext.jsx 
│   │   ├── data/               # Data ( dữ liệu mẫu )
│   │   │
│   │   ├── layouts/            # Layout components
│   │   │   ├── AdminLayout/
│   │   │   └── CustomerLayout/
│   │   │
│   │   ├── pages/              # Page components
│   │   │   ├── admin/          # Admin pages
│   │   │   ├── customer/       # Customer pages
│   │   │   └── ...
│   │   │
│   │   ├── services/           # API services ( chỉ dành cho NewsData)
│   │   │
│   │   ├── styles/             # Global styles
│   │   │
│   │   ├── utils/              # Utility functions
│   │   │
│   │   ├── App.jsx             # Root component
│   │   └── main.jsx            # Entry point
│   │
│   ├── .env                    # Environment variables
│   ├── .gitignore              # Git ignore file
│   ├── package.json            # Dependencies
│   ├── vite.config.js          # Vite configuration
│   └── tailwind.config.js      # Tailwind configuration
│
└── ...
```

### ⚙️ Backend (server)
```
server/
├── controllers/                # Route controllers
│   ├── AuthController.js
│   ├── ProductController.js
│   └── ...
│
├── data/                       # Static data/seeds
│   └── trainingData.js
│
├── mail/                       # Email templates & handlers
│   ├── EmailController.js
│   └── templates/
│
├── middlewares/                # Custom middlewares
│   ├── auth.js
│   └── ...
│
├── models/                     # Database models
│   ├── User.js
│   ├── Product.js
│   └── ...
│
├── routes/                     # API routes
│   ├── auth.js
│   ├── products.js
│   └── ...
│
├── uploads/                    # Uploaded files
│
├── utils/                      # Utility functions
│
├── .env                        # Environment variables
├── .gitignore                  # Git ignore file
├── package.json                # Dependencies
└── server.js                   # Entry point
```

## 🤝 Đóng góp
Mọi đóng góp đều được chào đón! Vui lòng:
1. Fork repository
2. Tạo branch mới 
3. Commit changes 
4. Push to branch 
5. Tạo Pull Request

## 📝 License
Dự án được phân phối dưới giấy phép MIT. Xem `LICENSE` để biết thêm thông tin.
