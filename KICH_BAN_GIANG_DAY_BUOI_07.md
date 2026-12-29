# KỊCH BẢN GIẢNG DẠY 1:1 — BUỔI 07: TƯ DUY LOGIC VỚI HÀM `IF`, `AND`, `OR`

> **Khóa học:** Kỹ năng Bảng tính thông minh & Tư duy dữ liệu với Google Sheets (GĐ3 — 12 buổi)  
> **Đối tượng:** Học sinh THCS (11–15 tuổi)  
> **Hình thức:** Dạy kèm 1:1 (Online / Offline)  
> **Thời lượng:** 100 phút  
> **Học liệu sử dụng:**
> - Slide 3D tương tác: [buoi-07-ham-if-and-or.html](buoi-07-ham-if-and-or.html) (20 trạm)
> - Bộ 4 phiếu bài tập (không gợi ý đáp án):
>   - Phiếu tổng hợp: [buoi-07-bai-tap.html](buoi-07-bai-tap.html)
>   - 🟢 Cơ bản: [buoi-07-bai-tap-2.html](buoi-07-bai-tap-2.html)
>   - 🟡 Vận dụng: [buoi-07-bai-tap-3.html](buoi-07-bai-tap-3.html)
>   - 🔴 Khó: [buoi-07-bai-tap-4.html](buoi-07-bai-tap-4.html)
> - **Sản phẩm tại lớp:** Hệ thống Tự động Xếp loại Học lực & Cảnh báo Ngân sách

---

## I. TỔNG QUAN PHÂN BỔ THỜI LƯỢNG (100 PHÚT)

| Chặng | Trạm trên Slide | Thời lượng | Trọng tâm sư phạm | Hoạt động chính |
| :--- | :--- | :---: | :--- | :--- |
| **1. Khởi động & 6 toán tử so sánh** | Trạm 1 – 4 | 12 phút | Gõ tay vs `IF` tự động; `<>` khác nhau | Nhẩm TRUE/FALSE với 6 toán tử so sánh |
| **2. IF đơn & IF lồng nhau (4 mức)** | Trạm 5 – 7 | 23 phút | Cấu trúc 3 phần; quy tắc từ cao xuống thấp | SVG Trạm 5, mẹo đếm dấu ngoặc `)))` |
| **3. AND/OR & Sandbox Trạm 9** | Trạm 8 – 11 | 23 phút | Phân biệt `AND` vs `OR`; ngoặc kép `"..."` | Chuyển 4 chế độ trên **Sandbox Trạm 9**, chỉnh điểm/hạnh kiểm |
| **4. Thử thách & Dự án tại lớp** | Trạm 12 – 16 | 27 phút | 4 lỗi logic hay gặp; làm sản phẩm thật | Trạm 13–14; tạo 2 Sheet *XepLoaiHocLuc* & *CanhBaoNganSach* |
| **5. Quiz 10 câu, Tổng kết & Giao BTVN** | Trạm 17 – 19 | 15 phút | Chấm nhanh, hé lộ Buổi 08 (`COUNTIF/SUMIF`) | Thi 10 câu Quiz Trạm 18, giao bài tập 3 mức độ |

---

## II. KỊCH BẢN CHI TIẾT & LỜI THOẠI GIÁO VIÊN (TEACHER SCRIPT)

### CHẶNG 1: KHỞI ĐỘNG & 6 TOÁN TỬ SO SÁNH (00–12 PHÚT · TRẠM 1–4)
- **Lời thoại gợi ý:** *"Em gõ tay chữ 'Khá' cho bạn Minh (7.9). Hôm sau điểm Minh lên 8.2 thì cột xếp loại có tự đổi thành 'Giỏi' không? Hôm nay mình dạy Google Sheets biết tự suy luận bằng hàm `IF`!"*
- Ôn nhanh 6 toán tử (`>`, `<`, `=`, `>=`, `<=`, `<>`) ở Trạm 4 — nhấn mạnh dấu `<>` là **khác nhau**.

### CHẶNG 2: IF ĐƠN & IF LỒNG NHAU (12–35 PHÚT · TRẠM 5–7)
- Giải phẫu 3 phần trên SVG Trạm 5: **Điều kiện**, **Giá trị nếu ĐÚNG**, **Giá trị nếu SAI**.
- **Nhấn mạnh:** Chữ phải bọc `"..."`, số thì **không** bọc để còn tính `SUM` được.
- Với `IF` lồng nhau 4 mức (Trạm 7): luôn kiểm tra từ **cao xuống thấp** (`>=8` → `>=6.5` → `>=5`) và đếm đủ số ngoặc đóng `)))`.

### CHẶNG 3: `AND` / `OR` & SANDBOX (35–58 PHÚT · TRẠM 8–11)
- Chốt quy tắc nhớ nhanh: **`AND` = khó tính (cần tất cả đều đúng)**; **`OR` = dễ tính (chỉ cần 1 đúng)**.
- Cho HS thao tác **Sandbox Trạm 9**: chuyển lần lượt 4 nút (`IF đơn`, `IF lồng`, `IF+AND`, `IF+OR`), chỉnh điểm `+ / −` quanh mốc biên `8.5`, `8.0`, `6.5`, `5.0`, và bấm đổi Hạnh kiểm `Tốt ↔ Khá`.
- Dạy Trạm 10 (*Cảnh báo ngân sách tuần* kết hợp khóa `$B$2` của Buổi 05).

### CHẶNG 4: THỬ THÁCH & DỰ ÁN TẠI LỚP (58–85 PHÚT · TRẠM 12–16)
- Làm miệng **Trạm 13 (Đoán kết quả)** và **Trạm 14 (Bác sĩ Sửa hàm `IF`)**.
- HS mở `sheets.new` tạo 2 Sheet:
  1. `XepLoaiHocLuc`: 8 học sinh, cột Xếp loại (IF lồng 4 mức), Học bổng (`IF+AND`), Nhắc nhở (`IF+OR`).
  2. `CanhBaoNganSach`: ô ngân sách chuẩn hàng 2 (`200.000 ₫`) + 4 tuần chi tiêu + cảnh báo tự động (khóa `$`).

### CHẶNG 5: QUIZ 10 CÂU, TỔNG KẾT & GIAO BTVN (85–100 PHÚT · TRẠM 17–19)
- Cho HS làm 10 câu Quiz Trạm 18, bấm lại các dot đỏ để giảng kỹ câu sai.
- Hé lộ Buổi 08: *Thống kê theo điều kiện (`COUNTIF`, `SUMIF`, `AVERAGEIF`)*.
- Giao BTVN phân hóa theo năng lực từ bộ 4 phiếu [buoi-07-bai-tap.html](buoi-07-bai-tap.html) – `bai-tap-4.html`.

---

## III. CHECKLIST CHUẨN BỊ
- [ ] Mở sẵn Slide [buoi-07-ham-if-and-or.html](buoi-07-ham-if-and-or.html) và bộ 4 Phiếu bài tập Buổi 07.
- [ ] Nhắc lại nhanh cách khóa ô `$` (Buổi 05) và bộ lọc (Buổi 06).
