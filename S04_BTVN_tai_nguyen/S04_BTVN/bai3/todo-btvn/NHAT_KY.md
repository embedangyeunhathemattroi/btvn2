# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: chưa được cung cấp
- Lớp: chưa được cung cấp
- Chế độ đã dùng trong Antigravity (Fast hay Planning): chưa dùng được; môi trường không có công cụ điều khiển Antigravity
- Cài đặt hỏi trước đã bật: chưa thể xác nhận
- Ngày làm: 10/12/2026

Đã commit khung yêu cầu trước khi triển khai. Vì không thể dùng Antigravity trong môi trường này, em tự thêm hàm `undone` theo hướng dẫn dự phòng. Bước giao agent chưa hoàn thành.

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Điểm xuất phát | `git init`, `git add .`, `git commit -m "Điểm xuất phát"` | Tạo commit `d070a8a`. |
| Khung yêu cầu | `node ../../bai2/kiem_khung.js YEU_CAU.md 4 6`, `git commit -m "Yêu cầu: lệnh undone"` | Kiểm hình thức đều ĐẠT, tạo commit `251c66d` trước khi sửa mã. |
| Trước khi triển khai: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | Bản lưu có `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`. |
| Trước khi triển khai: bộ kiểm tra | `node kiem_tra.js` | 5/8 tình huống đạt. |
| Sau khi tự triển khai: bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt. |
| Chạy thật và bản sau | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | Mở lại #1 thành `[ ]`; #2 chưa xong báo lỗi một dòng, mã 1; đánh dấu lại #1 để so bản lưu. |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không có khác biệt, mã thoát 0. |
| Xem mã đã sửa | `git status --short`, `git diff --stat`, `git diff -- todo.js` | Trước khi điền nhật ký, chỉ `todo.js` thay đổi: 15 dòng thêm, 2 dòng sửa. |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy trước và sau khi tự thêm `undone` | Từ 5/8 lên 8/8; bốn trường hợp lỗi đều giữ nguyên dữ liệu. |
| Diff (tệp nào bị đổi) | Xem `git status --short`, `git diff --stat` và nội dung diff | Chỉ `todo.js` đổi để thêm hàm, bảng lệnh và dòng hướng dẫn; không có tệp lạ. |
| Tự chạy app | Mở lại #1, xem list, thử lỗi #2, đánh dấu lại #1 rồi so hai bản lưu | `Đã mở lại #1: Đặt phòng họp`; list có #1 `[ ]` và #2 `[ ]`; lỗi `Việc #2 chưa xong.`; bản trước/sau giống nhau. |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone` và đăng ký lệnh trong `todo.js` | Giữ | Đạt 8/8; chạy thật in đúng và chỉ đổi trạng thái việc được chỉ định. |
| Không thấy chỗ hỏng trong phần đã sửa | Giữ | Diff không có dòng debug hay tệp ngoài phạm vi; lệnh cũ qua bộ kiểm tra. |

## 4. Số liệu

- Số lượt em gửi cho agent: 0 (không truy cập được Antigravity)
- Bộ kiểm tra ngay khi agent báo xong: không có; trước khi tự triển khai là 5/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không có agent tham gia

## Kết quả `git log --oneline` để nộp cùng nhật ký

```text
c983ce9 Thêm lệnh undone
251c66d Yêu cầu: lệnh undone
d070a8a Điểm xuất phát
```
