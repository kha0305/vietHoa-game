# Kho Việt Hóa Game — VietHoa Hub

Kho dữ liệu và gói bản dịch tiếng Việt chính thức dùng cho trình khởi chạy **VietHoa Hub** (`viethoa-hub.exe`).

---

## 1. Danh Sách Trò Chơi Đang Hỗ Trợ

| Trò chơi | Nền tảng | Phiên bản | Dung lượng gói |
| :--- | :--- | :---: | :---: |
| **Plague Inc: Evolved** | Unity | 1.0 | 29.49 MB |
| **PUKEY GODDESS SHOT TRICK** | Unreal Engine | 1.0 | 0.52 MB |
| **Untangle The Internet Demo** | Unity (BepInEx) | 1.0 | 1.60 MB |

---

## 2. Hướng Dẫn Sử Dụng (Dành Cho Người Chơi)

1. Truy cập mục **[Releases](https://github.com/kha0305/vietHoa-game/releases)** và tải tệp **`viethoa-hub.exe`** (~6.58 MB).
2. Mở `viethoa-hub.exe` (không cần cài đặt). Ứng dụng sẽ tự động:
   - Đồng bộ danh sách trò chơi mới nhất từ kho GitHub này.
   - Quét thư mục Steam trên máy để nhận diện các trò chơi đã cài đặt.
3. Chọn trò chơi cần Việt hóa và nhấn **Cài đặt Việt hóa**.
   - Nếu trò chơi không nằm trong thư mục Steam mặc định, nhấn **Chọn thư mục...** để trỏ tới thư mục chứa tệp `.exe` của trò chơi.
4. Khi muốn quay lại tiếng Anh gốc, mở trò chơi đó và nhấn **Gỡ bỏ Việt hóa**.

---

## 3. Cơ Chế An Toàn Dữ Liệu

- **Sao lưu tự động**: Trước khi ghi đè bất kỳ tệp nào của trò chơi, VietHoa Hub tự động tạo bản sao lưu `<tên_tệp>.bak` (chỉ tạo một lần để bảo toàn bản gốc).
- **Khôi phục sạch sẽ**: Mọi tệp được cài thêm hoặc ghi đè đều được ghi nhận trong `.viethoa_manifest_<id>.json`. Khi gỡ bỏ, toàn bộ tệp Việt hóa sẽ được xóa và tệp `.bak` được khôi phục nguyên trạng.
- **Lưu trữ bộ nhớ đệm**: Danh sách và ảnh bìa được lưu cache tại `%LocalAppData%\VietHoaHub\cache\` để chạy nhanh và hỗ trợ khi mất kết nối mạng.

---

## 4. Cấu Trúc Kho Dữ Liệu (Dành Cho Quản Trị Viên)

```text
vietHoa-game/
├── README.md           # Tài liệu hướng dẫn kho Việt hóa
├── games.json          # Danh sách cấu hình trò chơi và đường dẫn tải
├── icons/              # Ảnh bìa định dạng .jpg/.png (tỉ lệ 460x215)
└── packages/           # Gói bản dịch nén .zip (giải nén thẳng vào thư mục gốc game)
```

### Thêm trò chơi mới vào kho
1. Nén các tệp bản dịch (giữ đúng cấu trúc thư mục tương đối tính từ thư mục gốc của trò chơi) thành tệp `<id>.zip` và đặt vào `packages/`.
2. Đặt ảnh bìa vào `icons/<id>.jpg`.
3. Thêm một đối tượng mới vào `games.json` và đẩy lên nhánh `main`. Người dùng chỉ cần mở lại `viethoa-hub.exe` hoặc nhấn nút làm mới để thấy trò chơi mới mà không cần tải lại Launcher.