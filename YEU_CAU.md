# Yêu cầu cho lệnh `undone`

Họ tên: Nguyễn Sơn Minh
Lớp: CNTT1

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa việc đó trở về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay cách lưu của `todos.json`. Chỉ đổi trạng thái của đúng việc được chỉ định; số, tên và trạng thái của các việc khác giữ nguyên. Ba lệnh cũ `add`, `list`, `done` giữ nguyên. Mọi lỗi phải in đúng một dòng lý do ra stderr, thoát mã 1 và không ghi dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 đã xong: `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có #1 và #2 đều đã xong: `node todo.js undone 2` rồi `node todo.js list` in `#1 [x] A` và `#2 [ ] B`, chứng tỏ chỉ việc #2 đổi trạng thái.
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in một dòng lý do ra stderr, thoát mã 1, nội dung `todos.json` không đổi.
- Số không có trong danh sách hoặc việc chưa xong: `node todo.js undone 99` và `node todo.js undone 2` (khi #2 chưa xong) mỗi lệnh in một dòng lý do ra stderr, thoát mã 1, nội dung `todos.json` không đổi.
- Ba lệnh cũ vẫn đúng: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` in đúng như trước khi thêm `undone`.
```
