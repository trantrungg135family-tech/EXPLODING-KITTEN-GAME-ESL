# TODO

## Đang làm
(không có)

## Việc tiếp theo
1. Chờ giáo viên thử `Exploding-Kittens-Neon.html` trên máy chiếu và loa thật, rồi góp ý.
2. Chờ giáo viên: ảnh lá thật cho Defuse, Skip, Nope, Favor, See the Future, Shuffle, Attack và các lá mèo (bỏ vào `cards/` đúng tên, ví dụ `defuse.png`).
3. Có thể đổi tên file bỏ chữ "Neon" (hỏi giáo viên trước).
4. Phát hành GitHub Pages, viết hướng dẫn PDF tiếng Việt có ảnh.
5. Chưa làm (chưa duyệt): nhạc nền, lưu lịch sử lớp.

## Chờ giáo viên quyết định
(không có)

## Google Sheet câu hỏi
- Link: https://docs.google.com/spreadsheets/d/1-vwPqbRycBRiHu96Nzbvp_W7psmt4XW_pzlEwJdG5BQ/edit
- Tab `Yêu cầu` (sheetId 0): mỗi dòng một bộ câu hỏi. Cột: Tên bộ, Chủ đề, Độ tuổi, Trình độ, Độ khó, Số câu, Cách giao bài, Ghi chú thêm, Trạng thái. Hàng tiêu đề ở dòng 4.
- Tab `Câu hỏi` (sheetId 1): Tên bộ, Ô chữ, Câu hỏi, Đáp án, Trình độ, Duyệt (checkbox), Góp ý của giáo viên.
- Quy trình: GV điền dòng ở tab Yêu cầu, nhắn "tạo câu hỏi". Claude viết câu hỏi, thêm vào tab Câu hỏi (Duyệt = FALSE), đổi Trạng thái thành "Đã tạo, chờ duyệt". GV tick Duyệt hoặc ghi Góp ý; Claude sửa theo góp ý.
- Game đọc Sheet qua gviz JSONP (chạy được cả khi mở file từ máy). Chữ có nhiều câu đã duyệt thì chọn ngẫu nhiên một câu; câu không ghi ô chữ được xếp vào chữ còn trống. Link mặc định là Sheet trên, đổi được trong game.

## Đã xong
- Liên kết thư mục với repo GitHub. Tạo skill `context-relay`.
- Lối chơi đã duyệt: kết hợp ô chữ cái và rút bài, GV điều khiển, 2–6 đội, mỗi lượt liều rút tối đa 1 lá, có Attack và Nope.
- Cửa sổ Câu hỏi có khung "Lấy câu hỏi từ Google Sheet": Tải, chọn bộ, Dùng bộ này. Sheet đã chia sẻ công khai, GV đã duyệt 26 câu A–Z, đã tải thử thành công.
- Bỏ câu hỏi cứu nguy khi rút Mèo nổ: không có Defuse là BÙM ngay, luôn trừ 3 điểm (hằng số `BOOM_PENALTY`, không xuống dưới 0).
- Rare Card (giống slide PPT): 1 lá trong chồng bài. Lấy 5 điểm, hoặc lật: Change Points (đổi điểm với đội tự chọn) / Lose All Points (mất hết điểm), 50/50. Chưa có ảnh lá thật (`rare.png`, `change-points.png`, `lose-all.png`).
- Attack: đội kế tiếp bốc ngay 2 lá trong lượt của đội đánh, không phải trả lời câu hỏi trước (vẫn dùng được Skip, Nope).
- `Exploding-Kittens-Neon.html`:
  - Phong cách PPT hoạt hình (đỏ #99120F, cam #F15F29, vàng #F8DC31).
  - Chọn đội tự do (bấm đội hoặc phím 1–6), nút Kết thúc game giữa chừng.
  - Bố cục vừa khít 1366×768 và 1920×1080.
  - 14 âm thanh CC0 của Chequered Ink nhúng base64 (nguồn ghi trong `assets/CREDITS.md`).
  - Chơi thử 2 đội không lỗi. Chưa nghe âm thanh bằng tai.
- Gỡ `Exploding_Kittens_Game_Rules.pdf` khỏi repo (vẫn còn trên máy và trong lịch sử git cũ), thêm `*.pdf` vào .gitignore, trừ `docs/huong-dan*.pdf`.
- Ảnh từ PPT nằm trong `cards/` (đã có trong .gitignore, không lên GitHub). File `.pptx` cũng không lên repo.

## Ghi chú bàn giao
- Người dùng giao tiếp bằng tiếng Việt. Đọc `docs/QUY-TRINH-LAM-GAME.md` trước khi làm.
- Phiên phụ `ek-neon-game` (local_ad024a66-adcb-4187-a201-f2c075f873a1) đã làm file game, nắm rõ code: gửi việc sửa game cho phiên đó.
- Phiên phụ `ek-cau-hoi` (local_b72cb14a-e3ce-4e1f-b912-e31819f65a85): giáo viên gõ yêu cầu câu hỏi ở đó, phiên đó ghi vào Google Sheet. Gửi việc tạo/sửa câu hỏi cho phiên đó.
