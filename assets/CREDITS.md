# Nguồn tài nguyên (credits)

## Âm thanh

**Arcade Sound Effects Pack**, tác giả Chequered Ink
- Link: https://ci.itch.io/arcade-sound-effects-pack
- Giấy phép: Creative Commons CC0 / Public Domain (ghi trên trang gói, đã kiểm tra ngày 2026-12-08)
- File gốc: `Arcade_Sound_FX.zip`, 3.8 MB, 100 file .wav. Chỉ chép 14 file dùng trong game vào `assets/sfx/`.
- Trong `Exploding-Kittens-Neon.html` các tiếng này được nhúng dạng base64 (giảm còn 22 kHz) để game chạy offline bằng một file.

| Tiếng trong game | File |
|---|---|
| Trả lời đúng | `confirm_1.wav` |
| Trả lời sai | `uh-oh.wav` |
| Rút trúng mèo nổ | `siren.wav` |
| Nổ (BOOM) | `explosion_3.wav` |
| Gỡ bom | `powerup_3.wav` |
| Lá mèo cộng điểm | `collect_1.wav`, `animal_cat.wav` |
| Giữ lá trong tay | `equip_1.wav` |
| Dùng Skip | `boost.wav` |
| Nope | `blocked.wav` |
| Attack | `lightning.wav` |
| Bục vinh danh | `level_up.wav` |
| Mở câu hỏi | `select_1.wav` |
| Đổi lượt | `chime.wav` |

Các tiếng còn lại (rút bài, lật bài, nhịp tim, tích tắc, xáo bài) tự tổng hợp bằng Web Audio trong code.

## Hình ảnh

Hình lá bài, nền, logo và mèo lấy từ PowerPoint của giáo viên (template của taysteachingtoolkit.com, hình Exploding Kittens có bản quyền). Chỉ để trong `cards/` trên máy, **không đưa lên GitHub**. Khi không có `cards/`, game tự vẽ lá bài.
