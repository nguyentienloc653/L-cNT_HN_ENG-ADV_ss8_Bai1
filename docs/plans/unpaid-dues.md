# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff và tự quyết định bước tiếp theo, chưa sang task sau và không tự tạo commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc.

**Architecture:** Tách toàn bộ phần tính toán sang `src/dues.js` (xuất `unpaidLines(entries, members, month)`), tái sử dụng `MONTHLY_DUES`, `entriesOfMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; `src/app.js` chỉ đọc đối số, bắt lỗi tham số, gọi hàm, in kết quả và đặt mã thoát. Chỉ đọc `data/`.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth`, `loadEntries`, `loadMembers` có sẵn; không viết hàm mới cho tháng, tiền hay so tên.
- Lỗi tham số in bằng `console.error`, mã thoát 1.
- Không sửa `data/` kể cả khi chạy thử; không cài thêm gói npm.
- Không tự commit (`AGENTS.md`): xong mỗi task thì dừng để Nam kiểm tra diff.

---

### Task 1: Tạo `src/dues.js` tính người chưa nộp đủ và viết unit test

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` từ `src/dues.js`.

- [ ] **Step 1: Viết `src/dues.js`**

Tạo `src/dues.js` theo CommonJS. Trong `unpaidLines(entries, members, month)`:
1. Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp dương (`amount > 0`); bỏ qua khoản chi (`amount <= 0`).
2. Nếu tháng không có khoản nộp dương nào, trả về `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`.
3. Duyệt `members` theo thứ tự gốc trong danh sách, bỏ qua thành viên có `active === false`. Với mỗi thành viên đang hoạt động, cộng dồn `amount` các khoản nộp dương khớp tên qua `samePerson(e.name, member.name)`. Nếu tổng `< MONTHLY_DUES`, ghi nhận số còn thiếu `MONTHLY_DUES - paid`.
4. Nếu không còn ai thiếu, trả về `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`. Ngược lại trả về dòng đầu `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` theo sau là từng dòng `- ${item.name}: còn thiếu ${vnd(item.missing)}`.

- [ ] **Step 2: Viết `test/dues.test.js` và chạy thử**

Tạo `test/dues.test.js` dùng `node:test` và `node:assert` kiểm tra `unpaidLines` trên dữ liệu thật (`loadEntries()`, `loadMembers()`) cho các tháng `2026-11` (cộng dồn `"bình "` + `"Bình"`, bỏ qua chi `-120.000` của Linh và thành viên rời nhóm `An`), `2026-10` (mọi người đủ), `2026-12` (chưa có khoản nộp nào).

Run: `npm test`
Expected (mã thoát 0): `# fail 0` (toàn bộ 6 test cũ và các test mới đều qua).

---

### Task 2: Nối nhánh tháng hợp lệ của lệnh `unpaid` vào `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`), `unpaidLines` (`src/dues.js`).
- Produces: nhánh xử lý `command === 'unpaid'` trong `main(args)` của `src/app.js` cho trường hợp có `month` hợp lệ.

- [ ] **Step 1: Nạp `loadMembers` và `unpaidLines`, thêm nhánh `unpaid` vào `src/app.js`**

Trong `src/app.js`, thêm `loadMembers` vào destructuring từ `./ledger`, require `{ unpaidLines } = require('./dues')`. Trong `main(args)`, thêm nhánh `if (command === 'unpaid')` khi `month` hợp lệ: gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng phần tử bằng `console.log(line)`, trả về `0`.

- [ ] **Step 2: Kiểm lệnh `unpaid` với tháng có người thiếu, tháng nộp đủ và tháng chưa có khoản nộp**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

---

### Task 3: Bổ sung xử lý lỗi tham số cho `unpaid` trong `src/app.js` và kiểm tra hồi quy

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`).
- Produces: kiểm tra thiếu tháng và tháng sai dạng cho nhánh `unpaid` in qua `console.error` với mã thoát 1; cập nhật thông báo lệnh không hợp lệ thành `Các lệnh: total, unpaid`.

- [ ] **Step 1: Bắt lỗi thiếu tháng và tháng sai dạng trong `src/app.js`**

Trong nhánh `command === 'unpaid'` của `main(args)`:
1. Nếu `monthText === undefined`, gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`.
2. Đọc `const month = parseMonth(monthText)`; nếu `!month`, gọi `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả về `1`.
3. Ở dòng báo lệnh không có cuối `main(args)`, cập nhật danh sách lệnh thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm tra báo lỗi của lệnh `unpaid` và phần cũ không đổi**

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

Run: `node src/app.js total 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `git status --short data/`
Expected (mã thoát 0): không có dòng thay đổi nào (kết quả trống, dữ liệu trong data/ không đổi).
