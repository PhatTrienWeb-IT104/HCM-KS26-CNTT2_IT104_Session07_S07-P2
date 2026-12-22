## P2. Đo hộp trên trang bảng giá phòng của nhà nghỉ


- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: bốn lớp của hộp, `padding` viết gọn, viền thiếu kiểu nét, `margin: 0 auto`, `content-box` và `border-box` (Lesson 02)

**Bối cảnh.** Nhà nghỉ Mái Ngói có trang bảng giá năm loại phòng. Mỗi khối do một người viết CSS: có khối đặt `box-sizing` riêng, có khối không. Trên điện thoại trang bị kéo ngang được một đoạn, khung "Lều trong vườn" không thấy viền dù tệp có ghi `border`. Chủ nhà nghỉ muốn biết khối nào gây chuyện trước khi thêm quy tắc chung.

**Yêu cầu.** Đọc `bang-gia.html` và `css/style.css`, chưa mở trình duyệt:

1. Với sáu khối ở bảng dưới, dự đoán ở khung nhìn 390 px và 1280 px: bề rộng tính đến viền, bề rộng vùng nội dung, khoảng cách từ mép trái khối `.page` tới mép trái khối. Ghi phép tính.
2. Mở trang ở chế độ thiết bị, đo bằng hình hộp ở ngăn Computed; ghi số đo, đánh dấu dự đoán sai và giải thích.
3. Khối nào làm trang cuộn ngang ở 390 px, mép phải của nó ở đâu? Vì sao `.room-e` không có viền?
4. Thêm `* { box-sizing: border-box; }` vào đầu tệp, đo lại: khối nào đổi kích thước, khối nào không, vì sao.

Tệp phát: `P2.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `bang-gia.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng 1 là mẫu, đã đo) và câu trả lời ý 3, 4.

| Khối | Dự đoán ở 390 px (tính đến viền / nội dung / cách trái) | Dự đoán ở 1280 px | Đo được | Đúng/Sai |
|---|---|---|---|---|
| `.room-b` | 351 / 315 / 0 | 1152 / 1116 / 0 | như dự đoán | Đúng |
| `.room-a`, `.room-c`, `.room-d`, `.room-e`, `.note-box` | ... | ... | ... | ... |
