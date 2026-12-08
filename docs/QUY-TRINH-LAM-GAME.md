# Quy trình làm game cùng giáo viên (bài học từ Classroom Feud)

Dành cho các phiên Claude Code. Đọc trước khi làm game mới.

## Người dùng
- Giáo viên tiếng Anh, nhiều lớp (1A, 2A, 3A...), mỗi lớp ứng với một cấp Cambridge: Starters, Movers, Flyers, KET.
- Không phải lập trình viên. Viết tiếng Việt, câu ngắn, có lúc thiếu dấu. Trả lời bằng tiếng Việt, dễ hiểu, giải thích vì sao.
- Dùng game trên lớp với máy chiếu và loa: thao tác ít, nhanh, không phải nhớ đáp án.
- Muốn game đẹp, có âm thanh, ánh sáng, pháo giấy, bục vinh danh.

## Thứ tự làm
Có dữ liệu (câu hỏi) trước, rồi làm đẹp, rồi tự động hoá, cuối cùng phát hành (GitHub Pages) và viết hướng dẫn PDF tiếng Việt có ảnh.

## Cách làm việc
- Việc lớn: hỏi 2–4 câu có lựa chọn sẵn (AskUserQuestion), có lựa chọn đề xuất.
- Hiệu ứng: viết đề xuất chia nhóm, giáo viên duyệt từng mục rồi mới code. Không tự thêm tính năng chưa duyệt.
- Task nặng chạy ở session phụ (skill `context-relay`). Context 40–50%: cập nhật TODO.md, commit, push, clear.
- Kiểm tra một lần, đủ chắc chắn, báo kết quả, dừng.
- Giáo viên gửi lại y nguyên yêu cầu nghĩa là cách đang làm quá chậm: đổi cách.

## Kỹ thuật nên dùng lại
- Một file HTML tự chứa, JS thuần, không build. Âm thanh nhúng base64 hoặc tổng hợp bằng Web Audio.
- Song ngữ: object I18N (en/vi).
- localStorage tách theo nguồn mở: bản web và bản file:// không chung dữ liệu. Phải nói rõ.
- Google Sheet không cần API key: `https://docs.google.com/spreadsheets/d/<ID>/gviz/tq?tqx=out:csv&headers=1&sheet=<Tab>`. Mở bằng file:// thì dùng JSONP dự phòng. Sheet chia sẻ "ai có link đều xem được".
- So khớp đáp án chấp nhận lỗi gõ nhẹ. Đang chạy hiệu ứng thì xếp hàng đáp án mới, không bỏ.
- Hiệu ứng tắt khi máy bật "giảm chuyển động", trừ khi tick "bật bắt buộc". Đây là lý do hay gặp khi giáo viên kêu mất hiệu ứng.
- Tài nguyên ngoài chỉ dùng CC0, hoặc CC-BY có ghi công.
- GitHub Pages từ nhánh main. Push xong khoảng 1 phút link tự cập nhật.

## Lỗi đã gặp
| Lỗi | Nguyên nhân | Cách tránh |
|---|---|---|
| Mất hiệu ứng, âm thanh | Mở bản cũ ở Desktop hoặc bản xem trước trong app | Hỏi đang mở file nào. Đổi tên bản cũ cho rõ, chép bản mới ra Desktop |
| Gõ đáp án lúc ô đang lật bị mất | Ô nhập bị khoá | Xếp hàng câu trả lời |
| Lỡ commit PDF có bản quyền | `git add -A` | `*.pdf` trong .gitignore, chỉ ngoại lệ file hướng dẫn. Xem lại trước khi commit |
| Push từ shell của Claude lỗi | Không hiện được cửa sổ đăng nhập | Nhờ giáo viên push một lần ở terminal của họ |
| Không vào được cài đặt GitHub Pages | Trình duyệt trong app chưa đăng nhập | Giáo viên tự đăng nhập, Claude không gõ mật khẩu |
| Bản game ở Desktop biến mất | Session phụ dọn file | Sau session phụ, kiểm tra bản giáo viên hay mở |
| Không có Python, Node, ffmpeg | Máy Windows cơ bản | PowerShell 5.1, Excel, Edge headless để in PDF, PowerShell HttpListener làm máy chủ thử |

## Quy tắc bắt buộc
- Không gõ mật khẩu. Đăng nhập GitHub, Google do giáo viên tự làm.
- Commit dùng email noreply của GitHub. Không ghi email thật vào file nào.
- Không commit tài liệu có bản quyền.
- Git ở `C:\Program Files\Git\cmd\git.exe` nếu không có trong PATH.

## Checklist game mới
1. Đọc TODO.md, CLAUDE.md, file này.
2. Hỏi: chơi trên lớp thế nào, ai điều khiển, mấy đội, cấp độ, nguồn nội dung.
3. Làm bản chạy được, một file HTML, có dữ liệu thật.
4. Nối Google Sheet và bước duyệt của giáo viên.
5. Viết đề xuất hiệu ứng, chờ duyệt, rồi làm.
6. Giảm thao tác tay (ô nhập đáp án, phím tắt).
7. Thử một lần trong trình duyệt: luồng chính, âm thanh, dữ liệu.
8. Commit, push, kiểm tra link GitHub Pages.
9. Viết hướng dẫn tiếng Việt có ảnh, giải thích lý do.
10. Cập nhật TODO.md: đã xong gì, còn gì chờ giáo viên.
