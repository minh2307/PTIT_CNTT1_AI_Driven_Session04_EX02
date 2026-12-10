# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Nguyễn Sơn Minh
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast (Antigravity CLI, model `gemini-4-neon-low`)
- Cài đặt hỏi trước đã bật: Dùng `--mode accept-edits` của CLI: chỉ tự chấp nhận sửa tệp, không tự chạy lệnh terminal. Em đọc `git diff` và quyết định Giữ trước khi commit.
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: kiểm bản gốc | `node kiem_tra.js` (trên commit `f48614a`) | 5/8 đạt; hỏng tình huống 2–4 vì chưa có `undone`, đúng như đề. |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `ban_luu.txt` có `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt, không có tình huống hỏng. |
| Sau khi agent xong: bản sau | `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | `ban_sau.txt` giống `ban_luu.txt`: `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo`. |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì, mã thoát 0: hai bản giống nhau. |
| Xem agent đã sửa gì | `git status --short`, `git diff --stat` | Chỉ `M todo.js`; `1 file changed, 14 insertions(+), 2 deletions(-)`. Không có tệp mới. |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent báo xong | 8/8 đạt. Không có tình huống hỏng. |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat`, mở `git diff` đọc từng dòng | Agent chỉ sửa `todo.js`, không thêm tệp lạ, không đụng `HOP_DONG.md`, `YEU_CAU.md`, `kiem_tra.js`. Diff chỉ thêm hàm `undone`, đăng ký lệnh và nối thêm `| undone <số>` vào dòng hướng dẫn sẵn có. Ba lệnh cũ không bị đổi. |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc`, `node todo.js undone 2` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. `undone abc` in một dòng `Số việc không hợp lệ: "abc".` và thoát mã 1. `undone 2` (việc chưa xong) in một dòng `Việc #2 chưa được đánh dấu xong.` và thoát mã 1. Sau đó `done 1` đưa dữ liệu về đúng bản lưu. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent chỉ sửa `todo.js`, không tạo tệp thừa | Giữ | Đúng ràng buộc "chỉ sửa `todo.js`"; `git status --short` chỉ có `M todo.js`. |
| Hàm `undone` kiểm tra việc đã xong rồi mới đặt `task.done = false` | Giữ | Đúng yêu cầu; tình huống 2, 3, 4 và 8 của `kiem_tra.js` đều đạt. Không đụng `id`, `title` hay việc khác. |
| Lỗi in một dòng ra stderr và không ghi dữ liệu | Giữ | Tình huống 5–8 đạt; chạy thật `undone abc`, `undone 2` đều thoát mã 1 và `ban_sau.txt` vẫn giống `ban_luu.txt`. |
| Nối thêm `| undone <số>` vào dòng hướng dẫn cách dùng | Giữ | Chỉ sửa dòng `fail(...)` sẵn có khi gõ sai lệnh; không phải dòng in thừa khi lệnh chạy đúng, ba lệnh cũ vẫn đạt tình huống 1. |
| Không thấy chỗ hỏng | Giữ | Bằng chứng: `kiem_tra.js` 8/8; `git diff` chỉ thêm hàm `undone` và đăng ký lệnh; `git diff --no-index` không in gì; không có tệp lạ, không có `console.log` thừa, không có hàm không dùng. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1 (một lượt giao, không phải sửa lại)
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
