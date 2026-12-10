# Yêu cầu: lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` để mở lại một việc đã xong thành chưa xong.
Bối cảnh: App Todo chạy bằng Node 22 trong `todo.js`, đã có `add`, `list`, `done`; dữ liệu ở `todos.json` cùng thư mục với `todo.js`. `list` in `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói npm, không đổi tên hoặc cấu trúc `todos.json`. Chỉ đổi trạng thái việc được chỉ định; giữ nguyên việc khác và hành vi ba lệnh cũ. Khi lỗi, in một dòng nêu lý do, thoát mã 1, giữ nguyên dữ liệu.
Tiêu chí hoàn thành:
- Sau `node todo.js add "Đặt phòng họp"` và `node todo.js done 1`, `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`; `node todo.js list` in `#1 [ ] Đặt phòng họp` và giữ các việc khác nguyên trạng.
- `node todo.js undone` in một dòng báo thiếu số, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js undone abc` in một dòng báo số không hợp lệ, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js undone 99` in một dòng báo không có việc #99, thoát mã 1 và giữ nguyên `todos.json`.
- Với việc #2 chưa xong, `node todo.js undone 2` in một dòng báo việc chưa xong, thoát mã 1 và giữ nguyên `todos.json`.
- Với dữ liệu mới, `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` lần lượt in `Đã thêm #1: A`, `#1 [ ] A`, `Đã xong #1: A`.
```
