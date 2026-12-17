# Chưa nộp quỹ Implementation Plan

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng.

**Architecture:** Tạo hàm tính toán trong `src/dues.js`, rồi nối hàm đó vào `src/app.js`. Chỉ đọc dữ liệu.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn.
- Không sửa `data/`; không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo hàm tính người chưa nộp

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết hàm**

Tạo `src/dues.js`; dùng `MONTHLY_DUES`, `entriesOfMonth`, `monthLabel`, `vnd`, `samePerson`. Trả dòng tiêu đề và các dòng còn thiếu theo thứ tự `members`; nếu không có khoản nộp dương thì trả dòng báo chưa có; nếu mọi người đủ thì trả dòng mọi người đã nộp đủ.

- [ ] **Step 2: Kiểm cú pháp**

Run: `node --check src/dues.js`
Expected:
```
Không in gì.
Mã thoát: 0
```

### Task 2: Nối lệnh unpaid vào app

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` trong `src/dues.js`.
- Produces: `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Nối lệnh**

Tạo nhánh `unpaid`; thiếu tháng thì in cách dùng, sai tháng thì in câu lỗi như `total`; đúng tháng thì tải `loadEntries()` và `loadMembers()`, gọi `unpaidLines`, in từng dòng, đặt mã thoát.

- [ ] **Step 2: Kiểm tháng có người còn thiếu**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
Mã thoát: 0
```

- [ ] **Step 3: Kiểm tháng sai dạng**

Run: `node src/app.js unpaid 2026-13`
Expected:
```
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
Mã thoát: 1
```

### Task 3: Kiểm các trường hợp biên và phần cũ

**Files:**
- Test: `src/dues.js`, `src/app.js`

**Interfaces:**
- Kiểm lệnh `unpaid` và phần cũ `total`.

- [ ] **Step 1: Kiểm tháng mọi người đã nộp đủ**

Run: `node src/app.js unpaid 2026-10`
Expected:
```
Tháng 10/2026: mọi người đã nộp đủ.
Mã thoát: 0
```

- [ ] **Step 2: Kiểm tháng chưa có khoản nộp**

Run: `node src/app.js unpaid 2026-12`
Expected:
```
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
Mã thoát: 0
```

- [ ] **Step 3: Kiểm thiếu tháng**

Run: `node src/app.js unpaid`
Expected:
```
Cách dùng: node src/app.js unpaid <YYYY-MM>
Mã thoát: 1
```

- [ ] **Step 4: Kiểm test và lệnh total**

Run: `npm test`
Expected:
```
tests 6
pass 6
fail 0
Mã thoát: 0
```

Run: `node src/app.js total 2026-11`
Expected:
```
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
Mã thoát: 0
```

Run: `git status --short data/`
Expected:
```
Không in gì.
Mã thoát: 0
```
