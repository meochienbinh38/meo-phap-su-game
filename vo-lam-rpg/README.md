# Phong Vân Giang Hồ — HTML RPG

Game RPG võ hiệp thuần HTML/CSS/JavaScript, không cần framework hay server.

## Có trong bản v1

- Điều khiển nhân vật bằng WASD/phím mũi tên hoặc joystick cảm ứng.
- Đánh thường, 3 kỹ năng chủ động, mana, cooldown, potion.
- 3 bản đồ: Thanh Vân Trấn, Hắc Phong Lâm, Huyết Lang Cốc.
- Quái thường, tinh anh và boss; AI đuổi, đánh và tái sinh.
- EXP, lên level, điểm kỹ năng, tăng chỉ số.
- Trang bị ngẫu nhiên 5 độ hiếm, 4 ô trang bị, chỉ số phụ.
- Túi đồ, mặc/tháo/bán đồ.
- Cường hóa trang bị bằng vàng + Tinh Thạch, tối đa +10.
- Chuỗi nhiệm vụ chính dẫn tới boss và vòng endgame lặp lại.
- NPC Trưởng Lão, Dược Sư, Thợ Rèn.
- Lưu/đọc tiến trình bằng LocalStorage, autosave.
- Âm thanh WebAudio đơn giản, có nút tắt/mở.
- Responsive cho PC và điện thoại.

## Chạy game

Mở `index.html` trực tiếp hoặc phục vụ thư mục này bằng bất kỳ static web server nào.

Ví dụ:

```bash
python -m http.server 8080
```

Sau đó mở `http://localhost:8080/vo-lam-rpg/` nếu chạy từ thư mục gốc repository.

## Điều khiển PC

- `WASD` / phím mũi tên: di chuyển
- `Space`: đánh thường
- `1`: Kiếm Khí
- `2`: Ảnh Bộ
- `3`: Hộ Thể
- `Q`: dùng thuốc
- `F`: tương tác NPC/cổng
- `I`: túi đồ
- `K`: kỹ năng
- `C`: nhân vật
- `Esc`: đóng bảng

Trên điện thoại dùng joystick, cụm phím kỹ năng và nút tương tác khi tới gần NPC/cổng.

Dữ liệu save nằm trong LocalStorage với khóa `phongVanRPGSaveV1`.
