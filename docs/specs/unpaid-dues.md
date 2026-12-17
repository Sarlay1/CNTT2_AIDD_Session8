# Spec: lệnh in người chưa nộp quỹ tháng

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí có lệnh trong dấu `, dòng in ra đúng từng chữ trong dấu ` và mã thoát.
1. Tháng có người còn thiếu: `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`; `- Nam: còn thiếu 100.000 đ`; `- Hà: còn thiếu 50.000 đ` → mã thoát 0. Kết quả chỉ tính thành viên đang trong nhóm; cộng nộp nhiều lần; so tên bằng `samePerson`; khoản chi không tính vào phần đã nộp.
2. Tháng mọi người đã nộp đủ: `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng sai dạng: `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tháng: `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Không ảnh hưởng phần cũ và không sửa dữ liệu: `npm test` → `tests 6`, `pass 6`, `fail 0` → mã thoát 0; `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `git status --short data/` → không in gì → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc từng người.
- Ghi hay sửa sổ quỹ.
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào hoặc rời nhóm.
