# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: binhptit2810
- Lớp: HN_CNTT2
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối trực tiếp `q` và `phone` do người dùng nhập vào câu lệnh SQL (`LIKE '%" + q + "%'`), gây lỗi SQL Injection | Kẻ tấn công có thể chèn câu lệnh SQL tùy ý để đọc toàn bộ bảng `customers` (hoặc khai thác dữ liệu khác); vi phạm quy ước dùng tham số `?` trong `AGENTS.md` | Dùng truy vấn tham số hóa: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all(\`%${q}%\`, \`%${phone}%\`)` | `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trả `200` cùng toàn bộ 8 khách hàng (id 1..8) thay vì `[]` |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:28` | Nuốt exception trong khối `catch (e)` và trả `sendJson(res, 200, [])` như thể không có dữ liệu | Ẩn lỗi truy vấn/SQL thật, làm quầy tưởng khách chưa có và dễ tạo khách trùng; vi phạm `AGENTS.md` (không đổi lỗi thành mảng rỗng, để `src/server.js` ghi log và trả `500`) | Bỏ khối `try/catch` nuốt lỗi (để `src/server.js` bắt lỗi chung, ghi log và trả `500`), kết hợp dùng câu SQL có tham số `?` | `node scripts/try-api.js GET "/customers?q='"` làm câu SQL lỗi cú pháp nhưng API vẫn trả `200 []` thay vì báo lỗi `500` |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết hàm `normalizePhoneNumber` mới thay vì dùng lại `normalizePhone()` có sẵn trong `src/utils/phone.js`, và không đổi đầu số `+84`/`84` thành `0` | Vi phạm `AGENTS.md` (tìm trong `src/utils/` trước khi viết hàm mới) và không đáp ứng yêu cầu chị Ba khi khách đọc số kiểu `+84` | Import `normalizePhone` từ `../utils/phone` để chuẩn hóa SĐT (với tìm kiếm một phần có thể giữ phần xử lý đầu `+84`/`84` thành `0` rồi bỏ `[\s.-]`) | `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trả `200 []` dù khách id 1 có số `0900000101` |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng (hardcode) khóa SMS API `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn | Lộ secret vào lịch sử Git, ai đọc repo cũng lấy được khóa và khó xoay vòng khóa theo môi trường; vi phạm `AGENTS.md` | Đọc khóa từ biến môi trường `process.env.SMS_API_KEY` (khai báo tên biến trong `.env` cục bộ không commit lên Git) | `git show pr-2-notify-return:src/notify.js` cho thấy dòng 5 ghi cứng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` ngay trong repo |
| 2 | Bảo mật | Critical | `src/notify.js:10` | In toàn bộ `packet` (bao gồm trường `key: SMS_API_KEY`) ra log qua `console.log('[sms] gửi', JSON.stringify(packet))` | Mọi lần gửi SMS đều làm lộ khóa bí mật ra stdout/hệ thống log; vi phạm `AGENTS.md` ("không in khóa ra log") | Chỉ ghi log các trường không nhạy cảm (vd `{ to, content }`) hoặc loại bỏ/che trường `key` trước khi gọi `console.log` | `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh PR 2 in `[sms] gửi {"to":"0900000105","content":"Giặt ủi Cô Ba: đơn số 5 đã trả lúc 08:00, tổng 53.000đ. Cảm ơn quý khách.","key":"DEMO_NOT_A_REAL_KEY"}` |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Dùng khối `catch (e) {}` rỗng trong `notifyReturned`, nuốt toàn bộ lỗi gửi SMS hoặc định dạng ngày giờ | Lỗi xảy ra không có bất kỳ log hay cảnh báo nào nên tiệm không biết khách không nhận được tin; vi phạm `AGENTS.md` ("không để `catch` rỗng") | Trong `catch (e)` ghi log lỗi bằng `console.error('[sms] lỗi gửi tin:', e.message)` rồi trả `null` để không làm hỏng luồng trả đồ | Chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21 19:40:00' }));"` trên nhánh PR 2 trả `result: undefined` và không hề có log lỗi dù `customer` là `null` |
| 2 | Quy ước | Important | `src/routes/orders.js:63` | Đổi `const returnedAt = now()` thành `const returnedAt = new Date().toISOString()` trong `handleReturnOrder` | Đổi định dạng `returned_at` từ giờ Việt Nam (`YYYY-MM-DD HH:MM:SS`) sang chuẩn UTC ISO và bỏ qua biến môi trường `LAUNDRY_API_NOW`, vi phạm `AGENTS.md` và làm SMS báo sai giờ trả (`08:00` theo giờ máy thật thay vì `19:40`) mà `npm test` không bắt | Khôi phục `const returnedAt = now();` trong `src/routes/orders.js:63` và định dạng giờ lấy trực tiếp từ chuỗi `YYYY-MM-DD HH:MM:SS` | So sánh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`; trên nhánh PR 2 trả `"returned_at": "2026-12-31T01:00:14.449Z"` và dòng `[sms]` ghi `lúc 08:00` |

## Điểm làm tốt

- PR 1: Tuân thủ phạm vi nhỏ gọn (chỉ sửa `src/routes/customers.js`, `src/server.js`, thêm `test/find-customer.test.js`), đặt tên hàm đúng quy ước `handleFindCustomer`, kiểm tra thiếu `q` trả `400 MISSING_QUERY` và trả JSON dùng `snake_case`.
- PR 2: Tách logic gửi tin sang `src/notify.js` rõ ràng, sử dụng lại hàm `vnd()` từ `src/utils/money.js` để định dạng tiền tệ, không làm hỏng việc trả đồ khi gửi SMS lỗi và có thêm test mới trong `test/notify.test.js`.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi bảo mật mức Critical (PR 1 có SQL Injection; PR 2 hardcode khóa SMS trong mã và in khóa ra log), nuốt exception và vi phạm quy ước `AGENTS.md` (không tái sử dụng `normalizePhone`, đổi `now()` sang `new Date().toISOString()`). Cần sửa toàn bộ các lỗi trên và bổ sung test tương ứng trước khi merge.
