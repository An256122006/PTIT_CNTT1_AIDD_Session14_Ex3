# Bài 3: Nhật ký tái hiện, sửa và chống quay lại

- Họ tên: Đinh Trọng An
- Lớp: CNTT1
- Phiên bản Node (`node --version`): v22.18.0

Mức AI: AI-0 (không hỏi agent ở cả bốn bước).

Mỗi bước một dòng. Cột "Lệnh" ghi lệnh đã chạy (trong dấu backtick); cột cuối chép kết quả đọc được (dòng tổng kết, số tiền, dòng lỗi).

| Bước | Việc đã làm | Lệnh | Kết quả đọc được |
|---|---|---|---|
| 1. Giả thuyết | Chạy lệnh báo cáo 14/12–15/12 và thử thêm khoảng có đơn trả buổi sáng ở ngày cuối (16/12–17/12), đọc `src/routes/report.js:14-15`. Giả thuyết: câu SQL so sánh chuỗi `returned_at` (`YYYY-MM-DD HH:MM:SS`) với tham số `to` (`YYYY-MM-DD`, thiếu giờ) bằng `returned_at <= ?`, nên mọi đơn trả trong ngày cuối `to` đều có chuỗi lớn hơn `to` và bị loại. | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` và `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` | 14/12–15/12 ra `order_count: 2`, `total_amount: 156000` (chỉ có đơn 6, 7; thiếu đơn 8, 9 ngày 15/12). 16/12–17/12 ra `order_count: 0`, `total_amount: 0` (thiếu cả đơn 10 trả buổi sáng `08:00:00` ngày 17/12). |
| 2. Tái hiện | Tạo `test/revenue-last-day.test.js` kiểm tra 14/12–15/12 (đơn `[6, 7, 8, 9]`, `382000`) và 16/12–17/12 (đơn `[10]`, `36000`), kiểm tra đỏ đúng lý do rồi commit trước khi sửa mã. | `node ../check.mjs red test/revenue-last-day.test.js` và `git commit -m "Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối"` | `tests 2, pass 0, fail 2`; `Dòng lỗi: AssertionError`; `Đỏ đúng lý do`; commit `5e4827b`. |
| 3. Sửa đúng gốc | Sửa 1 dòng tại `src/routes/report.js:15` từ `.all(from, to)` thành `.all(\`${from} 00:00:00\`, \`${to} 23:59:59\`)`; không sửa test, không dọn tiện tay. | `git diff --stat` và `npm test` | Đổi đúng 1 tệp `src/routes/report.js` (`1 insertion(+), 1 deletion(-)`); `npm test`: `tests 11, pass 11, fail 0` (xanh hết); báo cáo 14/12–15/12 ra `order_count: 4`, `total_amount: 382000`. |
| 4. Chống quay lại | Cất bản sửa bằng `git stash`, chạy test tái hiện để chứng minh test đỏ khi lỗi quay lại, lấy lại bằng `git stash pop` để xác nhận test xanh lại rồi commit bản sửa. | `git stash push -- src/routes/report.js`, `node --test test/revenue-last-day.test.js`, `git stash pop`, `node --test test/revenue-last-day.test.js` | Cất bản sửa: `tests 2, pass 0, fail 2` (đỏ, `AssertionError`). Lấy lại bản sửa: `tests 2, pass 2, fail 0` (xanh); commit `1452d48`. |

- Lời đoán "giờ quốc tế" của anh thợ đúng hay sai, lệnh nào cho thấy: Sai. Lệnh `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` cho ra `order_count: 0`, `total_amount: 0` dù đơn id 10 trả buổi sáng lúc `08:00:00` ngày `2026-12-17`, chứng tỏ mọi đơn trong ngày cuối đều bị loại chứ không chỉ đơn buổi tối.
- Mã hai commit của em (`git log --oneline -2`): `1452d48 Sửa lỗi: bổ sung mốc giờ 00:00:00 và 23:59:59 khi lọc returned_at trong báo cáo doanh thu` ; `5e4827b Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối`
