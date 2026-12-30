# Portfolio Sample Template

Đây là bản mẫu **tông hồng pastel (Strawberry Milk)** đã **xóa trắng toàn bộ thông tin cá nhân, link báo cáo và nội dung bài tập riêng** để bạn (hoặc người khác) dễ dàng tùy biến lại thành Digital Portfolio mới.

## Cấu trúc thư mục

- `index.html` — Toàn bộ giao diện 10 tab (Trang chủ, Giới thiệu, Dự án, Bài 1–6, Tổng kết) với các chỗ trống `[Điền ...]`
- `avt.jpg` — Ảnh đại diện mẫu (chỉ cần thay bằng ảnh thật tên `avt.jpg`)
- `back.jpg` — Ảnh nền kẻ sọc xanh – kem sao trời
- `assets/` — Bộ 9 sticker trang trí nền trong suốt (`sticker_bow`, `sticker_camera`, `sticker_cat`, `sticker_cloud`, `sticker_compass`, `sticker_puffy_star`, `sticker_stars`, `washi_1`, `washi_3`)
- `ảnh báo cáo/` — Thư mục trống để bạn bỏ các ảnh minh họa (`Hình 1.jpg`, `Hình 2.jpg`, ...)

## Các bước sử dụng nhanh

1. **Thay ảnh đại diện:** Ghi đè ảnh của bạn vào file `avt.jpg`.
2. **Điền thông tin cá nhân:** Mở `index.html`, tìm kiếm các từ khóa trong ngoặc vuông như `[Họ và tên]`, `[MSSV]`, `[Ngành học]`, `[Tên trường]` và thay bằng thông tin của bạn.
3. **Gắn báo cáo Google Drive:** Thay các mã sau bằng File ID công khai (chế độ *Người xem / Viewer*) của bạn:
   - `DRIVE_FILE_ID_BAI_1` → `DRIVE_FILE_ID_BAI_6`
   - `ID_THU_MUC_CUA_BAN` (ở trang Tổng kết)
4. **Điền nội dung & ảnh từng bài:** Cập nhật các mảng dữ liệu trong thẻ `<script>` ở cuối file `index.html`:
   - `B1_STEPS` (Bài 1 — 12 bước cây thư mục)
   - `B2_KEYWORDS`, `B2_OPERATORS`, `B2_SOURCES` (Bài 2 — tìm kiếm & thẩm định tài liệu)
   - `B3_TASKS` (Bài 3 — so sánh prompt)
   - `B4_ECO`, `B4_TASKS`, `B4_LOGS` (Bài 4 — hệ sinh thái, Kanban & nhật ký nhóm)
   - `B5_TRIAD`, `B5_STAGES`, `B5_HOTSPOTS` (Bài 5 — sáng tạo nội dung với AI)
   - `B6_PROMPTS`, `B6_CHECKS` (Bài 6 — phản biện & bảng tự kiểm)
5. **Xuất bản lên GitHub Pages:** Đẩy toàn bộ nội dung trong thư mục này lên repository GitHub và bật **Settings → Pages → Deploy from branch (`main` / root)**.
