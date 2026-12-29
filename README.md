# Bài chờ đăng unitrux.vn / unitrux.com

Hàng đợi bài hẹn giờ. Các lượt tự động trên cloud đẩy file JSON vào `hen-gio/` (unitrux.vn) và `hen-gio-en/` (unitrux.com).
Workflow "Dang bai hang ngay unitrux.vn" của repo web kéo file mới từ đây ở mỗi lượt chạy (19:40, 20:20, 21:30, 06:00 giờ VN), rồi tự đăng đúng giờ hẹn.

- Tên file: `YYYY-MM-DD-<ten>.json`, nội dung là danh sách bài (mỗi bài có slug, publishedAt, content).
- File trùng tên với file đã có trên repo web thì bị bỏ qua; file sai định dạng cũng bị bỏ qua.
- Không xóa hay sửa file đã đẩy: muốn đổi thì đẩy file tên mới.
- `anh/<slug>/`: ảnh minh họa trong bài (WebP 1200x675). Bài gọi ảnh qua https://raw.githubusercontent.com/admincreu/unitrux-bai-cho-dang/main/anh/<slug>/<ten>.webp. Không xóa ảnh đã dùng.
