<div align="center">
  <img src="assets/icon/wallet_logo.png" alt="Your Wallet Logo" width="110" />
  <h1>Your Wallet</h1>
  <p><strong>Ứng dụng quản lý chi tiêu cá nhân thông minh xây dựng bằng Flutter &amp; Firebase</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-%5E3.13.4-0175C2?logo=dart&logoColor=white" alt="Dart" />
    <img src="https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Storage-FFCA28?logo=firebase&logoColor=black" alt="Firebase" />
    <img src="https://img.shields.io/badge/UI%20Design-Figma-F24E1E?logo=figma&logoColor=white" alt="Figma" />
  </p>

  <p>
    <a href="https://www.figma.com/design/QEtNsFrLRx8mHoXft177r8/%E1%BB%A8ng-d%E1%BB%A5ng-Qu%E1%BA%A3n-L%C3%AD-Chi-Ti%C3%AAu?node-id=1-4&t=ZqDZqEQo8EK8HarE-1">Thiết kế UI trên Figma</a>
  </p>
</div>

---

## Giới thiệu

**Your Wallet** là ứng dụng di động hỗ trợ theo dõi thu chi hằng ngày, quản lý nhiều ví tiền, thiết lập ngân sách theo danh mục/tháng, lưu giữ ảnh khoảnh khắc chi tiêu và trực quan hóa dữ liệu tài chính theo thời gian thực trên nền tảng **Flutter** và **Firebase**.

---

## Tính năng chính

### 1. Xác thực & Bảo mật tài khoản
- Đăng ký, đăng nhập bằng **Email / Mật khẩu** và **Google Sign-In**.
- Đăng nhập, liên kết và đặt lại mật khẩu bằng **Số điện thoại (OTP)**.
- Quên mật khẩu & đặt lại mật khẩu qua Email.
- Quản lý thông tin hồ sơ cá nhân và đăng xuất an toàn.

### 2. Tổng quan & Quản lý giao dịch
- **Trang chủ (`HomeScreen`)**:
  - Thẻ tổng số dư ví, phân biệt **Tổng thu** (xanh) và **Tổng chi** (đỏ).
  - Theo dõi tiến độ chi tiêu tháng hiện tại so với ngân sách và tổng chi trong ngày.
  - **Khoảnh khắc hôm nay**: chụp/chọn ảnh hóa đơn hoặc món chi tiêu trong ngày và mở nhanh chi tiết giao dịch.
  - **Tiện ích nhanh**: truy cập nhanh Ví, Danh mục, Ngân sách, Tổng kết tháng và Lịch sử giao dịch.
- **Thêm / Chỉnh sửa / Xóa giao dịch**:
  - Tự động cập nhật số dư ví theo thời gian thực qua Firestore Transaction.
  - Hỗ trợ đính kèm ảnh khoảnh khắc (ưu tiên upload Firebase Storage, tự động fallback lưu cục bộ nếu Storage chưa kích hoạt).
- **Lịch sử giao dịch (`TransactionListScreen`)**:
  - Gom nhóm giao dịch theo ngày, lọc theo tháng, loại giao dịch (**Tất cả / Thu / Chi**) và theo danh mục.

### 3. Quản lý ví & Danh mục
- **Quản lý ví (`WalletsScreen`)**: tạo, chỉnh sửa tên, loại ví (Tiền mặt, Ngân hàng, Ví điện tử, Khác), cập nhật số dư ví, đặt ví mặc định và xóa ví.
- **Quản lý danh mục (`CategoriesScreen`)**: danh mục Thu/Chi mặc định và tùy chỉnh danh mục riêng.

### 4. Ngân sách, Cảnh báo & Nhắc nhở
- **Đặt ngân sách (`SetBudgetScreen`)**:
  - Thiết lập mục tiêu tổng chi tiêu theo tháng và hạn mức riêng cho từng danh mục.
  - Hỗ trợ đặt tên hiển thị tùy chỉnh cho danh mục **Khác** theo từng tháng (ví dụ: *Du lịch*), đồng bộ hiển thị trên Lịch sử giao dịch, Lịch chi tiêu và Trang chủ.
  - Chỉnh sửa hoặc xóa ngân sách đã đặt.
- **Thông báo cục bộ (`LocalNotificationService`)**:
  - Cảnh báo khi chi tiêu danh mục chạm ngưỡng **90%** hoặc **vượt hạn mức**.
  - Nhắc nhở ghi chép giao dịch hằng ngày lúc **20:00** (bật/tắt trong Hồ sơ cá nhân).

### 5. Lịch chi tiêu, Thống kê & Tổng kết tháng
- **Lịch chi tiêu (`CalendarScreen`)**: xem giao dịch theo từng ngày trong tháng, đánh dấu ngày có giao dịch/ảnh khoảnh khắc và hiển thị dải ảnh khoảnh khắc của ngày được chọn.
- **Thống kê (`StatisticScreen`)**: biểu đồ tròn phân bổ chi tiêu theo danh mục và biểu đồ cột thu/chi theo ngày trong tháng.
- **Tổng kết tháng (`MonthSummaryScreen`)**: tổng hợp thu/chi, mức độ hoàn thành ngân sách và trạng thái chi tiêu từng danh mục.

### 6. Giao diện Sáng / Tối (Light & Dark Mode)
- Hỗ trợ chuyển đổi mượt mà giữa **Light Mode** (nền `#EAF3FF`) và **Dark Mode**, lưu tùy chọn theo từng tài khoản người dùng qua `ThemeController`.

---

## Công nghệ & Thư viện sử dụng

| Thành phần | Công nghệ / Package |
| :--- | :--- |
| Framework | Flutter & Dart (`^3.13.4`) |
| State Management | `provider` (`^6.1.5+1`) |
| Điều hướng | `go_router` (`^18.1.1`) |
| Backend & Lưu trữ | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage` |
| Đăng nhập | `google_sign_in`, `pinput` |
| Hình ảnh & Tệp | `image_picker`, `path_provider`, `path` |
| Thông báo | `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Lưu trữ cục bộ & Định dạng | `shared_preferences`, `intl` |
| Launcher Icon | `flutter_launcher_icons` |

---

## Cấu trúc thư mục

```text
lib/
├── app/            # Cấu hình định tuyến GoRouter (app_router.dart)
├── models/         # Mô hình dữ liệu (TransactionModel, CategoryModel, ...)
├── providers/      # Quản lý trạng thái (TransactionProvider, ExpenseProvider)
├── repositories/   # Tầng truy vấn dữ liệu Firestore
├── screens/        # Các màn hình giao diện chính & xác thực
├── services/       # Auth, OTP, LocalNotification, MomentImage, ThemeController, MonthSummaryLogic
├── theme/          # Bảng màu và cấu hình Light/Dark theme
├── widgets/        # Thành phần giao diện dùng chung (AppBottomNav, FinanceCard, MomentImage, ...)
├── firebase_options.dart
└── main.dart
```

---

## Hướng dẫn cài đặt & Chạy dự án

### 1. Yêu cầu môi trường
- Flutter SDK (tương thích Dart `^3.13.4`)
- Android Studio / Xcode hoặc thiết bị thật / máy ảo Android có Google Play Services
- Tài khoản Firebase đã cấu hình `google-services.json` (Android) / `GoogleService-Info.plist` (iOS)

### 2. Cài đặt thư viện
```bash
git clone https://github.com/Baro-ctrl/BTL_Your_Wallet.git
cd BTL_Your_Wallet
flutter pub get
```

### 3. Cấu hình Firebase (khi chạy trên máy mới)
- Bật các phương thức đăng nhập **Email/Password**, **Google**, **Phone** trong **Firebase Console -> Authentication -> Sign-in method**.
- Nếu sử dụng **Google Sign-In** hoặc **Phone OTP** trên Android, thêm **SHA-1** và **SHA-256** của máy vào **Project settings -> Your apps** trên Firebase Console, sau đó tải lại `android/app/google-services.json`.

### 4. Chạy ứng dụng
```bash
flutter run
```

### 5. Kiểm tra chất lượng mã nguồn & Kiểm thử
```bash
flutter analyze --no-pub
flutter test --no-pub
```

---

## Thiết kế & Tài liệu
- **Figma UI/UX**: [Ứng dụng Quản Lí Chi Tiêu](https://www.figma.com/design/QEtNsFrLRx8mHoXft177r8/%E1%BB%A8ng-d%E1%BB%A5ng-Qu%E1%BA%A3n-L%C3%AD-Chi-Ti%C3%AAu?node-id=1-4&t=ZqDZqEQo8EK8HarE-1)
