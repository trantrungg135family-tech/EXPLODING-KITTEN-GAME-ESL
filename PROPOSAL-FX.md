# Đề xuất: Exploding Kittens bản arcade neon

Giáo viên đánh dấu `[x]` vào mục muốn làm, xoá hoặc để trống mục không cần. Claude chỉ làm các mục đã duyệt.

Đã chốt: lối chơi kết hợp, giáo viên điều khiển trên máy chiếu, 2–6 đội, phong cách arcade neon tối, câu hỏi lấy từ Google Sheet có cột Approved.

Hình mèo, thẻ bài và âm thanh đều tự làm mới. Không dùng hình hay tên nhân vật gốc của Exploding Kittens vì có bản quyền.

## 1. Lối chơi (cần duyệt trước tiên)

Một lượt của một đội:
1. Đội chọn một ô chữ cái trên bảng. Câu hỏi hiện ra.
2. **Trả lời đúng:** được +1 điểm, rồi đội chọn *dừng* (giữ điểm an toàn) hoặc *rút bài* (có thể được thưởng lớn, có thể gặp mèo nổ).
3. **Trả lời sai:** bắt buộc rút 1 lá.
4. **Rút trúng mèo nổ:** nếu đội có thẻ Defuse thì dùng thẻ đó để gỡ bom. Nếu không có, đội được một câu hỏi cứu nguy trong 10 giây: đúng thì gỡ được bom, sai thì bom nổ.
5. **Bom nổ:** đội mất một nửa số điểm nhưng vẫn chơi tiếp. Không loại đội nào, để em nào cũng được chơi đến hết giờ.

Vì sao chọn cách này: học sinh tự quyết "dừng hay liều", nên trả lời đúng có giá trị thật và lớp luôn hồi hộp. Không loại đội giúp cả lớp tập trung đến cuối.

- [x] Duyệt lối chơi trên (giáo viên duyệt ngày 2026-12-08)
- [x] Mỗi lượt chỉ được liều rút tối đa 1 lá sau khi trả lời đúng (giáo viên chốt)

### Lá bài: dùng hình lá bài thật

Giáo viên muốn ưu tiên hình lá bài thật của Exploding Kittens. Hình bài thật có bản quyền, nên:
- Ảnh bài thật để trong thư mục `cards/` cạnh file game. Thư mục này **không đưa lên GitHub** (có trong `.gitignore`).
- Mở game bằng file trên máy có thư mục `cards/` → hiện bài thật.
- Mở bằng link web (GitHub Pages) → không có ảnh thật, game tự dùng bài neon tự vẽ.

Các lá dùng tên thật của bộ bài (tên ảnh cần đặt trong `cards/`):

- [x] **Exploding Kitten** (`exploding-kitten.png`): mèo nổ, số lá bằng số đội trừ 1
- [x] **Defuse** (`defuse.png`): giữ trong tay để gỡ bom
- [x] **Skip** (`skip.png`): bỏ qua lần rút bắt buộc tiếp theo
- [x] **See the Future** (`see-the-future.png`): xem trước 3 lá trên cùng
- [x] **Shuffle** (`shuffle.png`): xáo lại chồng bài
- [x] **Favor** (`favor.png`): thay cho lá "Steal", đội khác phải cho đội mình 1 điểm
- [x] **Lá mèo thường** (Tacocat, Cattermelon, Hairy Potato Cat, Beard Cat, Rainbow-Ralphing Cat): thay cho lá "+2/+3 Points", mỗi lá cộng điểm (`tacocat.png`...)
- [x] **Attack** (`attack.png`): đội kế tiếp phải rút 2 lá ở lượt của họ
- [x] **Nope** (`nope.png`): giữ trong tay, chặn lá Favor hoặc Attack nhắm vào đội mình

## 2. Hình ảnh và chuyển động

- [ ] Nền tối có lưới neon chạy chậm và đèn viền nhấp nháy theo màu đội đang chơi
- [ ] Chồng bài 3D ở giữa màn hình: lá bài bay lên, xoay và lật ra (khoảng 1 giây)
- [ ] Trước khi lật có 1 giây "rung hồi hộp": lá bài rung nhẹ, ánh sáng tối dần
- [ ] Mèo nổ: màn hình rung, chớp trắng, vụ nổ hạt neon, chữ **BOOM!** to
- [ ] Gỡ bom thành công: dây cháy tắt dần, hạt sáng màu xanh
- [ ] Trả lời đúng: viền xanh sáng lên, điểm bay vào bảng điểm của đội
- [ ] Trả lời sai: viền đỏ, ô câu hỏi rung
- [ ] Đồng hồ 10 giây cứu nguy: vòng neon co lại, đổi sang đỏ ở 3 giây cuối
- [ ] Bảng điểm bên cạnh: mỗi đội một màu neon, đội đang chơi được phóng to
- [ ] Kết thúc: bục vinh danh 1–2–3, pháo hoa theo màu đội thắng
- [ ] Mèo linh vật neon chớp mắt, phản ứng theo kết quả (vui, sợ, cháy đen)

## 3. Âm thanh

Âm thanh tự tổng hợp bằng code trong trình duyệt nên không vướng bản quyền, file nhẹ và chạy offline. Nhạc nền nếu có sẽ dùng nguồn CC0.

- [ ] Rút bài (tiếng bài trượt) và lật bài
- [ ] Nhịp tim tăng dần trong lúc lá bài rung hồi hộp
- [ ] Đúng: tiếng "ting" arcade. Sai: tiếng "bùm bùm" trầm
- [ ] Vụ nổ: tiếng nổ to có rung bass
- [ ] Gỡ bom: tiếng xì của dây cháy tắt, rồi tiếng reo
- [ ] Đồng hồ: tiếng tích tắc nhanh dần ở 3 giây cuối
- [ ] Giọng đọc câu hỏi tiếng Anh (bật/tắt được)
- [ ] Nhạc nền arcade nhỏ, tự giảm âm lượng khi có câu hỏi
- [ ] Nút tắt tiếng nhanh (phím M)

## 4. Thao tác cho giáo viên

- [ ] Phím tắt: `1`–`6` chọn đội, `Y` đúng, `N` sai, `D` rút bài, `S` dừng, `F` dùng Defuse, `H` ẩn bảng điều khiển, `M` tắt tiếng
- [ ] Nút "Hiện đáp án" để giáo viên không phải nhớ đáp án
- [ ] Hoàn tác lượt vừa rồi khi bấm nhầm
- [ ] Lưu lớp và lịch sử chơi trên máy (bản mở từ web và bản mở từ file không dùng chung dữ liệu)
- [ ] Song ngữ giao diện Anh/Việt
- [ ] Ô "bật hiệu ứng bắt buộc" cho máy đang bật chế độ giảm chuyển động

## 5. Câu hỏi

- [ ] Google Sheet: mỗi cấp độ (Starters, Movers, Flyers, KET) một tab, có cột Approved. Chỉ câu có `Y` mới vào game
- [ ] Gắn lớp với cấp độ (1A → Starters...)
- [ ] Bộ câu hỏi dự phòng cài sẵn trong game, dùng khi không có mạng

## Kỹ thuật (không cần duyệt)

Một file HTML tự chứa, JavaScript thuần, không cần cài đặt. Mở bằng file hay bằng link GitHub Pages đều chạy, chép sang USB được.
