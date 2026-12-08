---
name: context-relay
description: Quy trình giữ context của phiên chính ở mức thấp. Dùng khi được giao từ 2 task độc lập trở lên, khi người dùng nói "tiếp"/"làm tiếp" sau khi clear, và sau mỗi task để kiểm tra ngưỡng context 40%.
---

# Context relay

Phiên chính chỉ điều phối: chia task, giao việc, kiểm tra kết quả, ghi `TODO.md`.
Nếu phiên này được một phiên khác mở ra để làm 1 task, bỏ qua skill này: chỉ làm task đó và báo cáo.

## 1. Bắt đầu
Đọc `TODO.md`. Nếu còn việc dang dở thì làm tiếp từ đó. Kiểm tra phiên phụ cũ bằng
`list_sessions {"linked": true}` để không giao trùng.

## 2. Nhiều task: mỗi task một phiên phụ
- Ghi tất cả task vào `TODO.md` trước khi giao.
- Với mỗi task gọi `mcp__ccd_session__start_session`: `initiation: "user_asked"`,
  `context: "fresh"`, `use_worktree: false`, `wake_when_done: true`.
  `prompt` nêu task, file liên quan, tiêu chí hoàn thành và yêu cầu không commit, không đổi nhánh,
  không sửa `TODO.md`. `background` tóm tắt mục tiêu dự án.
- Các task sửa cùng file thì chạy lần lượt. Chỉ chạy song song khi file khác nhau.
- Task nhỏ (vài lệnh) làm luôn tại phiên chính.
- Khi phiên phụ báo xong: tự kiểm tra kết quả, cập nhật `TODO.md`, rồi commit.

## 3. Kiểm tra context
Sau mỗi task và trước khi nhận việc lớn, gọi `mcp__ccd_session_mgmt__get_usage` (`session_id: "self"`).
Từ 40% trở lên thì làm mục 4, không bắt đầu việc mới (ngưỡng trần 50%).

## 4. Bàn giao và clear
Làm đúng thứ tự:
1. Chờ hoặc ghi lại trạng thái các phiên phụ đang chạy.
2. Viết lại `TODO.md` đủ để một phiên không nhớ gì làm tiếp được.
3. `git add` các file của dự án (không thêm file chứa bí mật), commit, `git push -u origin main`.
4. Nếu push lỗi: ghi lỗi vào `TODO.md`, báo người dùng, **không clear**.
5. Nói với người dùng: đã push, sắp clear, gõ `tiếp` để chạy tiếp.
6. Gọi `mcp__ccd_session_mgmt__clear_session` (`session_id: "self"`) và kết thúc lượt ngay.

Nếu không có các công cụ trên (ví dụ Claude Code ở terminal): làm bước 2-4, rồi nhờ người dùng gõ `/clear`.
