# open-assets

Kho lưu trữ tài nguyên (icon, emoji, sticker, hình ảnh, video ngắn) dùng chung cho các dự án cá nhân.

## Cấu trúc

| Thư mục      | Nội dung                                  |
|--------------|-------------------------------------------|
| `icons/svg/` | Icon dạng vector (SVG)                    |
| `icons/png/` | Icon dạng ảnh (PNG)                       |
| `emoji/`     | Emoji                                     |
| `stickers/`  | Sticker (PNG/WebP/GIF)                    |
| `images/`    | Hình ảnh khác (ảnh nền, minh hoạ…)        |
| `videos/`    | Video ngắn, dung lượng nhỏ                |

## Cách dùng trong dự án

Clone repo về rồi copy file cần dùng vào dự án:

```bash
git clone https://github.com/nguyenphuhao/open-assets.git
```

Khi repo có asset mới, cập nhật bản đã clone:

```bash
git pull
```

## Quy ước

- Tên file: chữ thường, không dấu, nối bằng gạch ngang. Ví dụ: `arrow-left.svg`, `cat-happy.png`.
- Mỗi file phải nhỏ hơn 100 MB (GitHub từ chối file lớn hơn). Video dài nên lưu ở nơi khác.
