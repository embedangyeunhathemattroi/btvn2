# Yêu cầu cho lệnh `rename`

Họ tên: ...
Lớp: ...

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
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` để đổi tên một việc đã có và in tên cũ cùng tên mới.
Bối cảnh: App Todo chạy bằng Node 22; tệp chính `todo.js` có `add`, `list`, `done`; dữ liệu nằm ở `todos.json` cùng thư mục với `todo.js`. `list` in `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.
Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm, không đổi cấu trúc hay nơi lưu `todos.json`. Giữ nguyên số và trạng thái của việc được đổi tên, không đụng việc khác, giữ hành vi ba lệnh cũ. Lỗi phải in đúng một dòng nêu lý do ra stderr, thoát mã 1 và không ghi dữ liệu.
Tiêu chí hoàn thành:
- Sau `node todo.js add "Đặt phòng họp"`, `node todo.js rename 1 Đặt phòng họp lớn` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng họp lớn`; `node todo.js list` in `#1 [ ] Đặt phòng họp lớn`.
- Sau khi thêm việc #2 "Gửi lịch demo" và `node todo.js done 2`, `node todo.js rename 2 "Gửi lịch demo cho khách"` giữ #1 nguyên và `node todo.js list` in #2 là `#2 [x] Gửi lịch demo cho khách`.
- `node todo.js rename abc X` in một dòng báo số không hợp lệ, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js rename 99 X` in một dòng báo không có việc #99, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js rename 1` in một dòng báo thiếu tên mới, thoát mã 1 và giữ nguyên `todos.json`.
- `node todo.js rename 1 "   "` in một dòng báo tên mới rỗng, thoát mã 1 và giữ nguyên `todos.json`.
- Các lệnh cũ `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` lần lượt in `Đã thêm #1: A`, `#1 [ ] A`, `Đã xong #1: A` trên dữ liệu mới.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
