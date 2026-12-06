# Hồ sơ cá nhân - Trần Hữu Hiếu

Website hồ sơ cá nhân giới thiệu thông tin, học vấn, chứng chỉ, dự án và một số hình ảnh kỷ niệm.

**Website:** [https://huuhieu06.github.io/web-profile](https://huuhieu06.github.io/web-profile)

## Tính năng

- Trang chủ giới thiệu cá nhân và bộ sưu tập ảnh.
- Các trang riêng cho học vấn, chứng chỉ, dự án và thông tin liên hệ.
- Photobooth cho phép chụp ảnh bằng camera và tải ảnh về thiết bị.
- Biểu mẫu liên hệ mở ứng dụng nhắn tin SMS trên thiết bị.

## Chạy dự án

Mở `index.html` trên trình duyệt để vào trang chủ. Để sử dụng camera trong Photobooth, hãy chạy trang qua máy chủ cục bộ (chẳng hạn VS Code Live Server) hoặc HTTPS và cấp quyền truy cập camera cho trình duyệt.

## Cấu trúc dự án

```text
web-profile/
├── css/
│   ├── chungchi.css
│   ├── contact.css
│   ├── duan.css
│   ├── hocvan.css
│   └── style.css
├── html/
│   ├── chungchi.html
│   ├── duan.html
│   ├── error.html
│   ├── hocvan.html
│   ├── photobooth.html
│   ├── trangchu.html
│   └── ttlh.html
├── image/              # Ảnh đại diện, album và hình minh họa
├── js/
│   ├── contact.js
│   └── script.js
├── index.html          # Chuyển hướng đến trang chủ
└── README.md
```
