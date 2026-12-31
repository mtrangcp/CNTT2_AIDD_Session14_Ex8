## Critical

- **`src/routes/customers.js:23–25` — SQL injection.** `q` và chuỗi số điện thoại dẫn xuất được nối trực tiếp vào câu SQL. `prepare()` nhận câu lệnh đã ghép nên dữ liệu người dùng vẫn có thể bị SQLite diễn giải như cú pháp SQL. Điều này vi phạm `AGENTS.md:20`. Dùng tham số `?` cho cả hai điều kiện và so khớp chuỗi con theo nghĩa đen. Để kiểm tra, tạo khách tên `O'Connor` trong fixture rồi tìm bằng tên đó qua `URLSearchParams`. Hiện tại truy vấn lỗi và route trả `200 []`. Sau khi sửa, kết quả phải chứa đúng khách đó.

## Important

- **`src/routes/customers.js:12–21` — Tìm bằng số có `+84` bỏ sót khách.** Hàm mới lặp lại phần bỏ dấu phân cách trong `normalizePhone()` nhưng thiếu quy đổi đầu số `+84` sang `0`, trái quy ước tại `AGENTS.md:23`. Dùng `normalizePhone()` cho số đầy đủ và dùng chung logic chuẩn hóa khi hỗ trợ đoạn số. Với dữ liệu mẫu, `GET /customers?q=%2B84.900.000.103` trả `[]` dù phải tìm được khách ID `3`.
- **`src/routes/customers.js:22–28` — Lỗi cơ sở dữ liệu bị báo thành không tìm thấy khách.** `catch` trả `200 []`, khiến quầy có thể tưởng khách chưa tồn tại và bỏ mất log lỗi. Bỏ `catch` để `src/server.js:25–29` ghi log và trả `500 SERVER_ERROR` theo `AGENTS.md:21`. Để tái hiện, truyền DB giả có `prepare()` ném lỗi vào `createApp()` rồi tìm `Lan`. Hiện tại route trả `200 []`.
- **`src/routes/customers.js:19–25` — Gõ một dấu chấm trả về mọi khách.** Dấu chấm vượt qua kiểm tra `q` rỗng, sau đó bị loại bỏ khi chuẩn hóa và tạo mẫu so khớp số điện thoại rỗng. Chỉ áp dụng điều kiện số điện thoại khi chuỗi chuẩn hóa chứa chữ số. Với dữ liệu mẫu, `GET /customers?q=.` trả cả tám khách dù không có kết quả khớp.

## Minor

- **`test/find-customer.test.js:13–18` — Test số điện thoại chỉ kiểm số đầy đủ và khách đầu tiên.** Test vẫn xanh nếu route bỏ hỗ trợ đoạn số hoặc trả thêm khách sau kết quả đúng. Thêm các trường hợp `0103`, `0900.000.103` và `+84.900.000.103`, rồi kiểm tra mỗi truy vấn trả đúng danh sách ID `[3]`.

**Ready to merge? No.** Cần tham số hóa SQL, xử lý đúng đầu số `+84` và trả lỗi cơ sở dữ liệu theo quy ước trước khi merge.
