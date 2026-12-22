


## 1 & 2. Bảng dự đoán và kết quả đo

| Khối | Dự đoán ở 390 px (tính đến viền / nội dung / cách trái) | Dự đoán ở 1280 px (tính đến viền / nội dung / cách trái) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| `.room-b` | 351 / 315 / 0 | 1152 / 1116 / 0 | như dự đoán | Đúng |
| `.room-a` | 387 / 351 / 0 | 1188 / 1152 / 0 | như dự đoán | Đúng |
| `.room-c` | 330,8 / 280,8 / 10,1 | 971,6 / 921,6 / 90,2 | như dự đoán | Đúng |
| `.room-d` | 300 / 252 / 25,5 | 300 / 252 / 426 | như dự đoán | Đúng |
| `.room-e` | 351 / 291 / 0 | 1152 / 1092 / 0 | như dự đoán | Đúng |
| `.note-box` | 207,5 / 175,5 / 143,5 | 608 / 576 / 544 | như dự đoán | Đúng |

### Phép tính chi tiết cho từng khối
* **`.room-b` (mẫu):** Có `border-box`. Trừ 2 bên đệm ($16 \times 2 = 32$) và viền ($2 \times 2 = 4$) là $36\text{ px}$.
  * 390 px: $351 - 36 = 315\text{ px}$. Cách trái: $0$.
  * 1280 px: $1152 - 36 = 1116\text{ px}$. Cách trái: $0$.
* **`.room-a`:** Dùng `content-box`. Ruột = $100\%$ của `.page`. Cộng thêm đệm ($32$) và viền ($4$) là $36\text{ px}$ ra ngoài.
  * 390 px: Tổng $= 351 + 36 = 387\text{ px}$. Ruột $= 351\text{ px}$. Cách trái: $0$.
  * 1280 px: Tổng $= 1152 + 36 = 1188\text{ px}$. Ruột $= 1152\text{ px}$. Cách trái: $0$.
* **`.room-c`:** Dùng `content-box`. Ruột = $80\%$ của `.page`. Cộng đệm ($24 \times 2 = 48$) và viền ($1 \times 2 = 2$) là $50\text{ px}$. Vì `margin: 0 auto`, cách trái = $(\text{.page} - \text{tổng rộng}) / 2$.
  * 390 px: Ruột $= 351 \times 0,8 = 280,8\text{ px}$. Tổng $= 280,8 + 50 = 330,8\text{ px}$. Cách trái $= (351 - 330,8) / 2 = 10,1\text{ px}$.
  * 1280 px: Ruột $= 1152 \times 0,8 = 921,6\text{ px}$. Tổng $= 921,6 + 50 = 971,6\text{ px}$. Cách trái $= (1152 - 971,6) / 2 = 90,2\text{ px}$.
* **`.room-d`:** Có `border-box` nên tổng rộng cố định $300\text{ px}$. Trừ đệm trái/phải ($20 \times 2 = 40$) và viền ($4 \times 2 = 8$) còn ruột $300 - 48 = 252\text{ px}$.
  * 390 px: Cách trái $= (351 - 300) / 2 = 25,5\text{ px}$.
  * 1280 px: Cách trái $= (1152 - 300) / 2 = 426\text{ px}$.
* **`.room-e`:** Không ghi `width` nên tự vừa khít `.page`. Không có kiểu nét viền nên viền $= 0\text{ px}$. Chỉ trừ đệm trái/phải ($30 \times 2 = 60\text{ px}$).
  * 390 px: Tổng $= 351\text{ px}$. Ruột $= 351 - 60 = 291\text{ px}$. Cách trái: $0$.
  * 1280 px: Tổng $= 1152\text{ px}$. Ruột $= 1152 - 60 = 1092\text{ px}$. Cách trái: $0$.
* **`.note-box`:** Dùng `content-box`. Ruột = $50\%$ của `.page`. Cộng đệm ($16 \times 2 = 32\text{ px}$), không có viền. `margin-left: auto` đẩy sát sang phải nên cách trái $= \text{.page} - \text{tổng rộng}$.
  * 390 px: Ruột $= 351 \times 0,5 = 175,5\text{ px}$. Tổng $= 175,5 + 32 = 207,5\text{ px}$. Cách trái $= 351 - 207,5 = 143,5\text{ px}$.
  * 1280 px: Ruột $= 1152 \times 0,5 = 576\text{ px}$. Tổng $= 576 + 32 = 608\text{ px}$. Cách trái $= 1152 - 608 = 544\text{ px}$.


---

## 3. Khối nào làm trang cuộn ngang ở 390 px? Vì sao `.room-e` không có viền?

* **Khối gây cuộn ngang:** Là **`.room-a`** (Phòng đơn).
  * **Lý do:** `.room-a` có `width: 100%` (tức bằng $351\text{ px}$ của `.page`) nhưng lại dùng `content-box`, nên khi cộng thêm `padding` ($32\text{ px}$) và `border` ($4\text{ px}$), nó phình to thành $387\text{ px}$.
  * **Vị trí mép phải:** Vì `.page` bắt đầu cách mép trái màn hình $19,5\text{ px}$, nên mép phải của `.room-a` nằm ở $19,5 + 387 = 406,5\text{ px}$. Màn hình điện thoại chỉ rộng $390\text{ px}$, nên nó bị thò ra ngoài $16,5\text{ px}$, tạo thanh cuộn ngang.
* **Vì sao `.room-e` không có viền:**
  * Trong CSS có viết `border: 3px #8a5a2b;` nhưng **quên ghi kiểu nét viền** (ví dụ `solid`, `dashed`...).
  * Mặc định kiểu nét viền là `none` (không có gì), nên dù có khai báo độ dày `3px` và màu sắc, trình duyệt vẫn không vẽ viền và tính độ rộng viền là `0 px`. Để hiện viền, cần sửa thành `border: 3px solid #8a5a2b;`.

---

## 4. Khi thêm `* { box-sizing: border-box; }` vào đầu file CSS

Khi bật quy tắc chung này, mọi hộp đều tính `width` gộp cả `padding` và `border` vào bên trong:

* **3 khối ĐỔI kích thước (đều bị thu nhỏ lại):**
  * **`.room-a`:** Tổng rộng giảm từ $387\text{ px}$ về **$351\text{ px}$** (ở 390 px) và từ $1188\text{ px}$ về **$1152\text{ px}$** (ở 1280 px). Trang hết bị cuộn ngang trên điện thoại.
  * **`.room-c`:** Tổng rộng co đúng bằng $80\%$ của `.page` (**$280,8\text{ px}$** ở 390 px và **$921,6\text{ px}$** ở 1280 px), phần nội dung bị bóp nhỏ đi $50\text{ px}$.
  * **`.note-box`:** Tổng rộng co đúng bằng $50\%$ của `.page` (**$175,5\text{ px}$** ở 390 px và **$576\text{ px}$** ở 1280 px), phần nội dung bị bóp nhỏ đi $32\text{ px}$.
* **3 khối KHÔNG đổi kích thước:**
  * **`.room-b` và `.room-d`:** Vì trước đó đã tự khai báo `box-sizing: border-box;` rồi.
  * **`.room-e`:** Vì nó không khai báo `width` (để mặc định `width: auto`), trình duyệt luôn tự co giãn sao cho cả cục hộp vừa khít chiều rộng khối cha `.page` dù là `content-box` hay `border-box`.