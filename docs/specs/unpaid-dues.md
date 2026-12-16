# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn chạy lệnh in ra màn hình danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu thật là `data/ledger.json` và `data/members.json` hiện có. Chỉ tính thành viên có `active: true` lúc chạy lệnh; cộng dồn các khoản nộp dương trong tháng theo tên bằng `samePerson`; bỏ qua khoản chi (số âm); so với `MONTHLY_DUES` (100.000 đ) và in tên theo thứ tự trong `data/members.json`. Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ → mã thoát.

1. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0 (Bình nộp 2 lần gồm tên viết thường có khoảng trắng thừa được cộng dồn đủ 100.000 đ; Linh nộp dư 150.000 đ và có khoản chi -120.000 đ không trừ vào phần đã nộp nên đủ; An đã rời nhóm nên không tính).
2. `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0 (tháng mọi người đang trong nhóm đã nộp đủ).
3. `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0 (tháng chưa có khoản nộp nào trong sổ).
4. `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1 (tháng sai dạng, báo lỗi qua stderr như lệnh total).
5. `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1 (thiếu đối số tháng, báo lỗi qua stderr như lệnh total).
6. Phần cũ không đổi: `npm test` qua hết 6 test có sẵn; `node src/app.js total 2026-10` → `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)`; `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.
7. Sổ quỹ chỉ đọc, không ghi hay sửa dữ liệu: `git status --short data/` không in dòng thay đổi nào → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc trực tiếp cho thành viên (chỉ in danh sách ra màn hình để chị Linh tự nhắn).
- Ghi hay sửa sổ quỹ `data/ledger.json` hoặc danh sách thành viên `data/members.json`.
- Chuyển tiền nộp dư của một tháng sang tháng sau.
- Tính nghĩa vụ đóng quỹ theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét trạng thái `active` tại thời điểm chạy lệnh).
- Giao diện web hoặc giao diện đồ họa.
