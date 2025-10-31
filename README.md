# Firebase Login App

Ứng dụng Flutter đơn giản với Firebase Authentication (Email & Password).

## Tính năng

✅ Đăng nhập với email & password  
✅ Đăng ký tài khoản mới  
✅ Hiển thị thông tin user sau khi đăng nhập  
✅ Đăng xuất  
✅ Lắng nghe trạng thái đăng nhập với StreamBuilder  
✅ Hiển thị thông báo lỗi/thành công  

## Cấu trúc dự án

```
lib/
├── main.dart                    # Entry point, AuthWrapper
├── firebase_options.dart        # Firebase configuration
└── screens/
    ├── login_screen.dart        # Màn hình đăng nhập
    ├── register_screen.dart     # Màn hình đăng ký
    └── home_screen.dart         # Màn hình chính
```

## Cài đặt

### 1. Cài đặt dependencies

```bash
flutter pub get
```

### 2. Cấu hình Firebase

#### Cách 1: Sử dụng FlutterFire CLI (Khuyến nghị)

```bash
# Cài đặt FlutterFire CLI
dart pub global activate flutterfire_cli

# Đăng nhập Firebase
firebase login

# Cấu hình Firebase cho dự án
flutterfire configure
```

Lệnh này sẽ:
- Tạo hoặc chọn Firebase project
- Tự động tạo file `firebase_options.dart` với các thông tin cấu hình
- Kích hoạt các platform bạn cần (Android, iOS, Web...)

#### Cách 2: Cấu hình thủ công

1. Truy cập [Firebase Console](https://console.firebase.google.com/)
2. Tạo project mới hoặc chọn project có sẵn
3. Thêm app cho platform bạn cần:
   - **Android**: Tải file `google-services.json` → đặt vào `android/app/`
   - **iOS**: Tải file `GoogleService-Info.plist` → đặt vào `ios/Runner/`
   - **Web**: Copy config → thay vào `firebase_options.dart`

4. Kích hoạt **Email/Password** trong Authentication:
   - Firebase Console → Authentication → Sign-in method
   - Enable "Email/Password"

### 3. Chạy ứng dụng

```bash
flutter run
```

## Sử dụng

1. **Đăng ký tài khoản mới**:
   - Mở app → Nhấn "Đăng ký ngay"
   - Nhập email, password, xác nhận password
   - Nhấn "Đăng Ký"

2. **Đăng nhập**:
   - Nhập email và password đã đăng ký
   - Nhấn "Đăng Nhập"

3. **Xem thông tin & Đăng xuất**:
   - Sau khi đăng nhập, bạn sẽ thấy email và thông tin user
   - Nhấn "Đăng Xuất" để quay lại màn hình đăng nhập

## Packages sử dụng

- `firebase_core`: ^2.24.2
- `firebase_auth`: ^4.16.0

## Lưu ý

- File `firebase_options.dart` chứa placeholder values. Bạn cần cấu hình Firebase thực tế.
- Đảm bảo đã enable Email/Password authentication trong Firebase Console.
- Mật khẩu phải có ít nhất 6 ký tự (yêu cầu của Firebase).

## Xử lý lỗi

App xử lý các lỗi phổ biến:
- Email không hợp lệ
- Mật khẩu quá yếu
- Email đã được sử dụng
- Tài khoản không tồn tại
- Mật khẩu không đúng
- Và nhiều lỗi khác...

## License

MIT License
