# GitHub Pages Static Code

Bộ code đã được chuyển từ HTML WordPress sang bản static chạy được trên GitHub Pages.

## Cách dùng nhanh

1. Tạo repo mới trên GitHub.
2. Upload file `index.html` vào root repo.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**.
5. Chọn branch `main` và folder `/root`.
6. Bấm **Save**.

## Ghi chú

- Code đã bỏ WordPress admin bar, plugin CSS/JS thừa, wpDiscuz, RankMath UI và shortcode động.
- Ảnh đang dùng link tuyệt đối từ `tairoblox.com`, nên khi lên GitHub Pages vẫn hiển thị nếu domain gốc cho phép tải ảnh.
- Nút tải đã được chuyển thành bản static trỏ về bài gốc để tránh lỗi CORS/AJAX trên GitHub Pages.
