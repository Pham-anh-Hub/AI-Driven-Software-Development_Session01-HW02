# Bài tập 2: S01-C2 Mở lại việc đã xong

### 1. Phân tích từng dòng của bản agent

- **`function reopen(list, id) {`**: Khai báo hàm `reopen` nhận danh sách `list` và mã `id` cần mở lại, đúng với đầu vào cần xử lý.
- **`const task = list.find(t => t.id === id);`**: Tìm phần tử có `id` trùng khớp trong `list` (trả về `undefined` nếu không có), bản thân dòng này không làm hỏng dữ liệu nhưng đang giữ tham chiếu trực tiếp đến phần tử gốc.
- **`task.done = false;`**: Gán trực tiếp `done = false` lên object tìm được, **sai cả hai yêu cầu** vì làm thay đổi dữ liệu gốc và sẽ ném lỗi `TypeError` làm hỏng trang khi `id` không còn trong danh sách (`task` là `undefined`).
- **`return list;`**: Trả về chính mảng `list` ban đầu thay vì mảng mới, **sai yêu cầu giữ nguyên danh sách gốc**.

