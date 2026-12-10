# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: ...
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): ...
- Cài đặt hỏi trước đã bật: ...
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | `9/9 tình huống đạt.` Không có tình huống hỏng. |
| Diff | `git status --short`, `git diff --stat` | Agent đã đụng đúng 1 tệp: `todo.js` (`22 +++++++++++++++++++---`, +19/-3 dòng), không thêm tệp lạ hay cài gói npm. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | `rename` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; `list` hiện `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Do PowerShell xuất tệp UTF-16LE nên git báo `Binary files differ`; đối chiếu nội dung cho thấy `#1 [x] Đặt phòng họp` giữ nguyên, chỉ đổi đúng dòng `#2 [ ] Gửi lịch demo` thành `#2 [ ] Gửi lịch demo cho khách`. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng | Giữ | `node kiem_tra.js` đạt `9/9`, `git status --short` chỉ thấy `todo.js`, chạy thật đổi đúng tên việc #2 và giữ nguyên việc #1. |
| Tách `resolveTask` dùng chung cho `done` và `rename` | Giữ | Tránh lặp logic kiểm tra số hợp lệ và tìm việc, đồng thời giữ nguyên hành vi 3 lệnh cũ `add`, `list`, `done`. |
| Ghép `args.slice(1).join(' ').trim()` cho tên mới và kiểm tra thiếu/rỗng | Giữ | Hỗ trợ tên nhiều từ không cần dấu nháy và thoát mã 1 giữ nguyên `todos.json` khi thiếu tên mới hoặc tên mới toàn khoảng trắng. |

## 3. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không
