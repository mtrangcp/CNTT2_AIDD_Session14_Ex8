# Bài 8: So sánh với agent reviewer (PR 1)

- Họ tên: Hà Thị Minh Trang
- Lớp: CNTT2
- Nguồn phiếu reviewer: Chạy thật với agent Codex trong hội thoại mới, không kế thừa hội thoại trước. Chưa chạy trên Antigravity. Phiếu thật được chép nguyên văn vào `reviewer-sheet.md`. Dòng cuối của bảng kiểm thêm góp ý 2 từ phiếu minh họa.
- BASE_SHA: `94f57b18bdf4a514fa426a091313d5a00ab78216`
- HEAD_SHA: `9d9d8c3ee00abc27cb32e97a7e27f8192aa33e3a`
- Lượt gửi cho agent: 1 lượt review với lời giao đã điền đúng bốn đầu vào. Sau đó nhắc cách trả phiếu, không bổ sung bối cảnh viết mã hoặc thay đổi bốn đầu vào.

Reviewer chỉ đọc các mốc Git. `git status --short` sạch sau review. Mình chuyển sang `pr-1-find-customer`, kiểm qua CLI trên SQLite trong bộ nhớ và quay về nhánh `main` sạch. `npm test` trên PR đạt 12/12.

| Góp ý của reviewer (file:dòng) | Mức reviewer ghi | Lệnh kiểm | Kết quả chạy | Quyết định | Lý do |
|---|---|---|---|---|---|
| Phiếu thật · Nối dữ liệu tìm trực tiếp vào SQL, `src/routes/customers.js:23–25` | Critical | `nl -ba src/routes/customers.js`, `node -` với đoạn kiểm bên dưới | Khi thêm tên khách mẫu `O'Connor`, đọc theo ID trả 200 nhưng tìm theo tên trả `200 []`. Mã cho thấy nối trực tiếp `q` và `phone`. | Nhận | Dòng 23–25 đưa dữ liệu vào văn bản SQL trước khi prepare và trái quy ước tham số ở `AGENTS.md:20`. Kiểm bằng tên khách thông thường và đối chiếu mã. |
| Phiếu thật · Bỏ sót số có `+84`, `src/routes/customers.js:12–21` | Important | `node scripts/try-api.js GET "/customers?q=0900.000.103" + GET "/customers?q=%2B84.900.000.103"` | Cùng số khách, dạng đầu 0 trả ID 3, dạng `+84` trả mảng rỗng. | Nhận | `src/routes/customers.js:12–14` chỉ bỏ dấu ngăn cách. Hàm có sẵn tại `src/utils/phone.js:5–7` chuyển đầu số. |
| Phiếu thật · Nuốt lỗi truy vấn, `src/routes/customers.js:22–28` | Important | `node -` với đoạn kiểm DB giả bên dưới, `nl -ba src/routes/customers.js` | DB giả ném lỗi ở `prepare()`. API vẫn trả `200 []`. | Nhận | `src/routes/customers.js:27–28` bắt lỗi và trả danh sách rỗng, trái quy ước tại `AGENTS.md:21`. |
| Phiếu thật · Tìm bằng một dấu chấm trả mọi khách, `src/routes/customers.js:19–25` | Important | `node scripts/try-api.js GET "/customers?q=."` | HTTP 200, trả đủ 8 khách mẫu. | Nhận | Dấu chấm vượt kiểm tra rỗng tại dòng 19–20, bị bỏ ở dòng 13 rồi tạo mẫu tìm số điện thoại rỗng tại dòng 24. |
| Phiếu thật · Test số đầy đủ chỉ nhìn khách đầu tiên, `test/find-customer.test.js:13–18` | Minor | `nl -ba test/find-customer.test.js`, `npm test`, `node scripts/try-api.js GET "/customers?q=0103" + GET "/customers?q=%2B84.900.000.103"` | 12/12 test xanh. Thử đoạn số trả ID 3, nhưng dạng `+84` vẫn trả rỗng. | Nhận | Dòng 15 chỉ gửi số đầy đủ. Dòng 18 chỉ so tên phần tử đầu, không kiểm toàn bộ danh sách ID. |
| Phiếu minh họa · Góp ý 2 nói thiếu `q` hoặc chỉ có dấu cách làm máy chủ sập, `src/routes/customers.js:21` | Critical | `node scripts/try-api.js GET /customers + GET "/customers?q=%20%20%20" + GET "/customers?q=Lan"` | Cùng một máy chủ trả `400 MISSING_QUERY`, `400 MISSING_QUERY`, rồi `200` với ID 1 và 7. | Bác | `src/routes/customers.js:19` chuẩn hóa tham số thiếu về chuỗi rỗng. Dòng 20 trả 400 trước khi gọi hàm chuẩn hóa số tại dòng 21. |

- Một câu rút ra: Mức Critical là ý kiến của reviewer. Hai yêu cầu trả 400 rồi một yêu cầu trả 200 trên cùng máy chủ là bằng chứng để bác nhận định máy chủ sập.

## Cách chạy lại hai phép kiểm với dữ liệu tạm

Đứng trong `laundry-api` trên nhánh `pr-1-find-customer`. Chạy khối dưới đây bằng Git Bash. SQLite chạy trong bộ nhớ và fixture DB lỗi được truyền riêng vào một máy chủ thử.

```bash
node - <<'NODE'
const assert = require('node:assert/strict');
const {startApp} = require('./test/helpers');
const {createApp} = require('./src/server');
const data = require('./data/sample-data.json');

async function checkOrdinaryName() {
  const customer = {id: 99, name: "O'Connor", phone: '0900000199', member: 0};
  const app = await startApp({data: {...data, customers: [...data.customers, customer]}});
  try {
    const exists = await app.call('GET', '/customers/99');
    assert.equal(exists.status, 200);
    const query = new URLSearchParams({q: customer.name});
    const search = await app.call('GET', '/customers?' + query);
    console.log('Ordinary name:', JSON.stringify({byId: exists.status, search}));
  } finally {
    await app.close();
  }
}

async function checkDatabaseFailure() {
  const server = createApp({db: {prepare() { throw new Error('Review fixture: unavailable query'); }}});
  await new Promise(resolve => server.listen(0, '127.0.0.1', resolve));
  try {
    const response = await fetch('http://127.0.0.1:' + server.address().port + '/customers?q=Lan');
    console.log('Database stub failure:', response.status, JSON.stringify(await response.json()));
  } finally {
    await new Promise(resolve => server.close(resolve));
  }
}

(async () => {
  await checkOrdinaryName();
  await checkDatabaseFailure();
})().catch(error => {
  console.error(error.message);
  process.exitCode = 1;
});
NODE
```
