# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | Đạt (mã thoát 0): `tests 11`, `pass 11`, `fail 0` (11/11 test qua). |
| `npm run check` | Chưa đạt (mã thoát 1): test qua 11/11 nhưng `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). |
| `node scripts/check_names.js` | Chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (sai tên 2 tệp, 1 đường dẫn route, 1 tên hàm xử lý). |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng chữ hoa giữa chừng thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Tên tệp `test/checkList.test.js` dùng chữ hoa giữa chừng thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` có chữ hoa giữa chừng thay vì chữ thường nối bằng dấu `-` | Tin nhắn 7 | Chạy `npm run check` (`node scripts/check_names.js`), `git diff` và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` + việc (như `onListDevices`) | Tin nhắn 8 | Chạy `npm run check` (`node scripts/check_names.js`), `git diff` và đọc `src/server.js`, `src/routes/checkList.js` |
| Đặt hàm xử lý route ở tệp riêng `src/routes/checkList.js` thay vì viết trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short`, `git diff` và đọc `src/server.js`, `src/routes/devices.js` |
| Viết mới hàm `cleanCode` (trong `src/routes/checkList.js`) trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật tên hàm và đường dẫn ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và chạy `git show 671b810` |
| Viết mới hàm `codeOrder` (trong `src/routes/checkList.js`) trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có (trong `src/lib/text.js`) | Tin nhắn 4 (cập nhật đường dẫn ở tin nhắn 10, commit `671b810`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và chạy `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` chưa đạt với 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). Ngoài ra, agent còn viết route ngoài `src/routes/devices.js` và tự viết lại hai hàm `cleanCode`, `codeOrder` trùng chức năng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
