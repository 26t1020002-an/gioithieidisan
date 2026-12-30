# Hue Heritage AI

Website giới thiệu Di sản, Du lịch, Ẩm thực và Lịch trình khám phá Huế.

## Cấu trúc thư mục
- `index.html`: Trang chủ
- `pages/du-lich/`: Trang tổng quan & 5 trang con (`dai-noi.html`, `chua.html`, `lang-tam.html`, `canh-dep.html`, `lang-nghe.html`)
- `pages/am-thuc/`: Trang tổng quan & 4 trang con (`dac-san.html`, `mon-nuoc.html`, `che-hue.html`, `mon-kho.html`)
- `pages/ai-travel/index.html`: Công cụ gợi ý lịch trình du lịch Huế
- `pages/cua-hang/index.html`: Đặc sản & quà tặng Huế
- `pages/ban-do/index.html`: Bản đồ tuyến điểm tham quan & ẩm thực
- `css/style.css`: Giao diện chung toàn trang
- `js/main.js`: Xử lý menu di động, ảnh dự phòng và AI Travel Planner
- `assets/`: Thư mục chứa `images/`, `videos/`, `icons/`


## Firebase Authentication, Firestore và Storage

1. Mở `js/firebase.js` và xác nhận `firebaseConfig` thuộc đúng dự án Firebase của bạn.
2. Trong Firebase Console, bật Authentication → Sign-in method → Email/Password.
3. Tạo Cloud Firestore Database.
4. Mở Firestore Rules, dán nội dung `firestore.rules` và Publish.
5. Bật Firebase Storage. Mở Storage Rules, dán nội dung `storage.rules` và Publish.
6. Thêm domain chạy website vào Authentication → Settings → Authorized domains (ví dụ `localhost`).
7. Chạy website qua máy chủ local (không mở trực tiếp bằng `file://`).

Hồ sơ được lưu tại `users/{uid}`. Avatar tải từ máy tính được lưu trong Firebase Storage tại `users/{uid}/avatar/`; URL tải xuống được lưu vào trường `photoURL` trong Firestore. Ảnh gợi ý và URL ảnh ngoài được lưu dưới dạng URL trong hồ sơ.

**Lưu ý:** Rules trong hai file trên là mẫu bảo vệ theo UID; cần triển khai lên đúng Firebase project. Không thể xác nhận quyền truy cập thực tế hoặc đồng bộ trên thiết bị thứ hai nếu chưa đăng nhập và kiểm thử với Firebase project đang hoạt động.
