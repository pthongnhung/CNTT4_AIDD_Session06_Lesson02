# Quy ước dự án device-api

## Lệnh

- Chạy kiểm đầy đủ gồm test và kiểm tên: `npm run check`
- Chạy riêng bộ test: `npm test`
- Chạy riêng script kiểm tên: `node scripts/check_names.js`
- Khởi chạy API ở http://localhost:3000/devices: `npm start`

## Cấu trúc thư mục

- `src/server.js`: máy chủ HTTP thuần (`createServer`) và bảng `routes` (đường dẫn cố định đặt trước đường dẫn có `:code`).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`), ưu tiên đường dẫn từ biến môi trường `DEVICE_DATA`.
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON thống nhất và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `data/devices.json`: tệp dữ liệu sổ mượn thật của nhóm.
- `scripts/check_names.js`: script kiểm quy ước tên tệp, đường dẫn route và tên hàm xử lý.
- `test/start_server.js`: khởi chạy API trên cổng trống cùng bản sao `data/devices.json` ở thư mục tạm cho `test/devices.test.js` và `test/text.test.js`.

## Quy ước code

- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang (`-`), không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên `on` + việc (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã gọi `normalizeCode`, xếp mã (`LT-2` trước `LT-10`) gọi `compareCode`, so tên người gọi `sameName` từ `src/lib/text.js`; không viết lại hàm trùng chức năng.
- Trả kết quả gọi `reply` (`{ "ok": true, "data": ... }`), trả lỗi gọi `replyError` (`{ "ok": false, "code": "...", "message": "..." }`) từ `src/lib/reply.js`.
- Test API khởi tạo qua `startServer` trong `test/start_server.js` để không chạm vào dữ liệu thật.

## Không được làm

- Không sửa tay `data/devices.json` và không gửi `POST` vào API đang chạy khi thử (đây là sổ mượn thật của nhóm; test đã tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để làm bài kiểm tên qua (đây là luật đặt tên chung của nhóm; sai tên thì sửa tên trong mã).
- Không cài thêm gói npm (dự án dùng Node thuần `node:http`, không dùng thư viện ngoài).
- Không tự chạy `git commit` (Nam cần đọc diff trước rồi mới commit).
