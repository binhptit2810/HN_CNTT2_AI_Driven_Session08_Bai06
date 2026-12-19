# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm (chị Linh), mình muốn in ra màn hình danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau mà không phải tự dò sổ.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ → mã thoát.
1. Tháng có người chưa nộp đủ (tháng 11/2026 — kiểm luôn người nộp thiếu, cộng dồn nhiều lần nộp, so tên bỏ khoảng trắng và hoa thường, bỏ khoản chi của người chi, bỏ người đã rời nhóm): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ (tháng 10/2026 — kiểm luôn khoản chi không trừ vào phần đã nộp): `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ (tháng 12/2026): `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng sai giá trị (tháng 13): `node src/app.js unpaid 2026-13` → in ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Tháng sai định dạng (gõ MM/YYYY thay vì YYYY-MM): `node src/app.js unpaid 11/2026` → in ra stderr `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Thiếu đối số tháng: `node src/app.js unpaid` → in ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
7. Không ảnh hưởng phần cũ và không sửa dữ liệu: `npm test` qua hết (0 test lỗi, mã thoát 0); `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` (mã thoát 0); `git status --short data/` không in gì (mã thoát 0).

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động (chị Linh tự nhắn riêng từng người).
- Ghi hay sửa sổ quỹ trong `data/` (lệnh chỉ đọc dữ liệu).
- Chuyển tiền nộp dư sang tháng sau (phần nộp vượt 100.000 đ trong một tháng không bù sang tháng khác).
- Tính nghĩa vụ nộp quỹ theo ngày vào nhóm hay ngày rời nhóm (chỉ xét `active` tại thời điểm chạy lệnh).
- Giao diện web.

## Quy tắc tính và định dạng đã chốt
- Chỉ xét thành viên đang trong nhóm (`active: true` trong `data/members.json` lúc chạy lệnh), giữ nguyên thứ tự trong `data/members.json` và in đúng tên như trong `data/members.json`.
- Trong tháng cần xem (`entriesOfMonth`), chỉ tính các khoản nộp (`amount > 0`); khoản chi (`amount < 0`) không tính vào phần đã nộp của người chi.
- Nếu tháng không có khoản nộp (`amount > 0`) nào trong sổ thì in đúng một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.` (mã thoát 0).
- Với mỗi thành viên đang trong nhóm, cộng dồn mọi khoản nộp của người đó trong tháng (so tên bằng `samePerson`); nếu tổng đã nộp nhỏ hơn `MONTHLY_DUES` (100.000 đ) thì người đó còn thiếu `MONTHLY_DUES - đã nộp` (in bằng `vnd`).
- Nếu không ai còn thiếu thì in `Tháng <MM/YYYY>: mọi người đã nộp đủ.` (mã thoát 0).
- Nếu có ít nhất một người còn thiếu thì in dòng đầu `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)`, sau đó mỗi người một dòng `- <tên>: còn thiếu <số tiền>` (mã thoát 0).
- Thiếu đối số tháng in ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` (mã thoát 1); tháng không đọc được bằng `parseMonth` in ra stderr `Tháng không hợp lệ: <đối số> (cần dạng YYYY-MM, ví dụ 2026-11)` (mã thoát 1).

## Ràng buộc (từ AGENTS.md)
CommonJS (`require`, `module.exports`); lệnh mới tính toán trong một tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; gọi lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `loadEntries`, `loadMembers`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; `npm test` qua hết.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `node src/app.js unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/` và cách tổ chức test mới trong `test/`.
