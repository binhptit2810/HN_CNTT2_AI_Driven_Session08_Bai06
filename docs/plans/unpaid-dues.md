# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt (`docs/specs/unpaid-dues.md`). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau và không tự thực hiện commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc riêng.

**Architecture:** Tách phần tính toán và định dạng sang tệp mới `src/dues.js` (`unpaidMembers`, `unpaidLines`), kèm unit test và CLI test trong `test/dues.test.js`. `src/app.js` chỉ đọc đối số, kiểm tra lỗi đầu vào, gọi `unpaidLines`, in kết quả và đặt mã thoát. Chỉ đọc `data/`, không ghi.

**Tech Stack:** Node 22, CommonJS (`require`, `module.exports`), `node:test`, không cài thêm gói npm.

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng lại `parseMonth`, `monthLabel` (`src/month.js`), `loadEntries`, `loadMembers`, `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`), không viết lại hàm đã có.
- Tính toán đặt trong `src/dues.js`; `src/app.js` chỉ nối lệnh, in kết quả và đặt mã thoát.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`; không cài thêm gói npm; không tự commit (xong mỗi task dừng để Nam đọc diff).
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tính danh sách thành viên đang trong nhóm còn thiếu quỹ

**Files:**
- Create: `src/dues.js`
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `samePerson` (`src/people.js`).
- Produces: `unpaidMembers(entries, members, month)` trả về `{ hasPayments, owing }`, trong đó `hasPayments` là `true` khi tháng có ít nhất một khoản `amount > 0`, còn `owing` là mảng `{ name, remaining }` theo đúng thứ tự `members` cho các thành viên `active: true` có tổng khoản nộp (`amount > 0`, so tên bằng `samePerson`) nhỏ hơn `MONTHLY_DUES`.

- [ ] **Step 1: Tạo `src/dues.js` với hàm `unpaidMembers`**

Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, giữ các khoản nộp có `amount > 0` (bỏ qua khoản chi `amount < 0`). Nếu không có khoản nộp nào thì trả `{ hasPayments: false, owing: [] }`. Ngược lại, duyệt `members` giữ đúng thứ tự, bỏ qua người có `active !== true`, cộng dồn `amount` các khoản nộp khớp `samePerson(entry.name, member.name)`. Nếu tổng nhỏ hơn `MONTHLY_DUES`, thêm `{ name: member.name, remaining: MONTHLY_DUES - paid }` vào `owing`. Xuất `{ unpaidMembers }`.

- [ ] **Step 2: Tạo `test/dues.test.js` kiểm `unpaidMembers`**

Viết test dùng `node:test` và `node:assert` (chỉ đọc `data/`, không ghi):
- Tháng `2026-11` trên sổ thật: `hasPayments` là `true`, `owing` gồm đúng `[{ name: 'Nam', remaining: 100000 }, { name: 'Hà', remaining: 50000 }]` (kiểm luôn Bình cộng dồn `"bình "` + `"Bình"` đủ 100.000, Linh nộp 150.000 không bị trừ khoản chi `-120000`, An `active: false` bị bỏ qua).
- Tháng `2026-10` trên sổ thật: `hasPayments` là `true`, `owing` là `[]`.
- Tháng `2026-12` trên sổ thật: `hasPayments` là `false`, `owing` là `[]`.
- Dữ liệu mẫu trong bộ nhớ có duy nhất một khoản chi (`amount < 0`) trong tháng: `hasPayments` là `false`, `owing` là `[]`.

- [ ] **Step 3: Chạy kiểm tra Task 1**

Run: `node --test test/dues.test.js`
Expected: mọi test đơn vị cho hàm tính danh sách đều qua (`# fail 0`), mã thoát 0.

Run: `npm test`
Expected: toàn bộ test có sẵn và test mới đều qua (`# fail 0`), mã thoát 0.

Dừng lại để Nam đọc diff trước khi sang Task 2.

---

### Task 2: Định dạng các dòng in cho ba trường hợp kết quả của `unpaid`

**Files:**
- Modify: `src/dues.js`
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidMembers(entries, members, month)` (Task 1); `MONTHLY_DUES` (`src/ledger.js`); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`).
- Produces: `unpaidLines(entries, members, month)` trả về `string[]` đúng từng chữ theo spec cho ba trạng thái: chưa có khoản nộp, mọi người đã nộp đủ, và có người còn thiếu.

- [ ] **Step 1: Thêm `unpaidLines` vào `src/dues.js`**

Gọi `unpaidMembers(entries, members, month)` và `label = monthLabel(month)`:
- Nếu `!hasPayments`: trả `[\`Tháng ${label} chưa có khoản nộp nào trong sổ quỹ.\`]`.
- Nếu `owing.length === 0`: trả `[\`Tháng ${label}: mọi người đã nộp đủ.\`]`.
- Ngược lại: trả dòng đầu `\`Tháng ${label}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})\``, tiếp theo mỗi phần tử trong `owing` một dòng `\`- ${item.name}: còn thiếu ${vnd(item.remaining)}\``.
Xuất `{ unpaidMembers, unpaidLines }`.

- [ ] **Step 2: Bổ sung test cho `unpaidLines` trong `test/dues.test.js`**

Kiểm tra `unpaidLines` trả đúng từng dòng với `2026-11`, `2026-10`, và `2026-12` trên dữ liệu sổ thật.

- [ ] **Step 3: Chạy kiểm tra Task 2**

Run: `node --test test/dues.test.js`
Expected: mọi test đơn vị cho hàm tính và định dạng đều qua (`# fail 0`), mã thoát 0.

Run: `npm test`
Expected: toàn bộ test qua hết (`# fail 0`), mã thoát 0.

Dừng lại để Nam đọc diff trước khi sang Task 3.

---

### Task 3: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js` (Task 2); `loadEntries`, `loadMembers` (`src/ledger.js`); `parseMonth` (`src/month.js`).
- Produces: nhánh `command === 'unpaid'` trong `src/app.js` đọc tháng bằng `parseMonth`, in từng dòng từ `unpaidLines` ra stdout và trả mã thoát 0.

- [ ] **Step 1: Sửa `src/app.js` để nối lệnh `unpaid`**

Import thêm `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Trong `main(args)`, thêm nhánh `if (command === 'unpaid')` đọc tháng bằng `parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)` rồi in từng dòng bằng `console.log`, trả `0`. Cập nhật thông báo lệnh không có ở cuối `main` thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm tra các trường hợp tháng hợp lệ theo spec**

Run: `node src/app.js unpaid 2026-11`
Expected: mã thoát 0, in ra stdout:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.

Run: `npm test`
Expected: toàn bộ test qua hết (`# fail 0`), mã thoát 0.

Dừng lại để Nam đọc diff trước khi sang Task 4.

---

### Task 4: Xử lý lỗi đầu vào cho lệnh `unpaid` và kiểm tra hồi quy phần cũ

**Files:**
- Modify: `src/app.js`
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: nhánh `unpaid` trong `src/app.js` (Task 3) và `parseMonth` (`src/month.js`).
- Produces: báo lỗi qua `console.error` kèm mã thoát 1 khi thiếu đối số tháng hoặc tháng sai dạng, giống quy ước lệnh `total`; test CLI kiểm tra đầy đủ stdout, stderr và mã thoát.

- [ ] **Step 1: Bổ sung kiểm tra lỗi đầu vào trong `src/app.js`**

Ở đầu nhánh `if (command === 'unpaid')`:
- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`.
- Nếu `!month` (kết quả `parseMonth(monthText)` là `null`): gọi `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả `1`.

- [ ] **Step 2: Bổ sung test CLI cho lệnh `unpaid` trong `test/dues.test.js`**

Dùng `child_process.spawnSync` gọi `node src/app.js unpaid` cho đủ sáu trường hợp (`2026-11`, `2026-10`, `2026-12`, `2026-13`, `11/2026`, thiếu tháng) và kiểm tra đúng stdout/stderr cùng mã thoát `0` hoặc `1`.

- [ ] **Step 3: Kiểm tra đủ các trường hợp lỗi và phần cũ không đổi**

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

Run: `node src/app.js unpaid 11/2026`
Expected: `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát 1.

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0.

Run: `npm test`
Expected: toàn bộ test qua hết (`# fail 0`), mã thoát 0.

Run: `git status --short data/`
Expected: không in dòng nào, mã thoát 0.

Dừng lại để Nam đọc diff.
