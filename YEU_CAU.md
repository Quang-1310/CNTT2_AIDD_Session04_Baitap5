# Yêu cầu cho lệnh `rename`

Họ tên: Hoàng Minh Quang
Lớp: CNTT2

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` vào app Todo để đổi tên một việc đã có và in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal qua lệnh `node todo.js <lệnh> [tham số]`. Tệp chạy chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong tệp `todos.json` cùng thư mục. Khi chạy `list`, mỗi việc in dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`; khi lệnh không làm được thì in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu.

Ràng buộc: Chỉ sửa `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm. Không đổi cách lưu của `todos.json`. Lệnh `rename <số> <tên mới>` giữ nguyên số id, trạng thái xong/chưa xong và không đụng tới các việc khác; tên mới hỗ trợ nhiều từ kể cả khi không có dấu nháy. Nếu số không hợp lệ, không có trong danh sách, thiếu tên mới hoặc tên mới rỗng thì không thay đổi `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.

Tiêu chí hoàn thành:
- Có việc #1 [x] "Đặt phòng họp" và #2 [ ] "Gửi lịch demo": chạy `node todo.js rename 2 "Gửi lịch demo cho khách"` in đúng `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`, thoát mã 0, và `node todo.js list` hiện `#2 [ ] Gửi lịch demo cho khách` (giữ nguyên #1, số và trạng thái).
- Tên mới nhiều từ không có dấu nháy: với việc #1 [x] "Đặt phòng họp", chạy `node todo.js rename 1 Đặt phòng họp lớn` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn` và `node todo.js list` vẫn giữ nguyên trạng thái `[x]`.
- Số không hợp lệ: chạy `node todo.js rename abc X` in một dòng nêu lý do, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Số không có trong danh sách: chạy `node todo.js rename 99 X` (khi không có việc #99) in một dòng nêu lý do, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Thiếu tên mới: chạy `node todo.js rename 1` in một dòng nêu lý do, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Tên mới rỗng: chạy `node todo.js rename 1 "   "` in một dòng nêu lý do, thoát mã 1 và giữ nguyên nội dung `todos.json`.
- Ba lệnh cũ chạy y như trước: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` cho kết quả và cập nhật `todos.json` đúng như trước.
```

## Tự kiểm

- [x] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Mục tiêu chỉ một việc.
- [x] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [x] Ràng buộc nêu rõ cái gì không được đụng tới.
- [x] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [x] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
