# KỊCH BẢN GIẢNG DẠY 1:1 — BUỔI 06: SẮP XẾP (`SORT`) & BỘ LỌC DỮ LIỆU (`FILTER`)

> **Khóa học:** Kỹ năng Bảng tính thông minh & Tư duy dữ liệu với Google Sheets (GĐ3 — 12 buổi)  
> **Đối tượng:** Học sinh THCS (11–15 tuổi)  
> **Hình thức:** Dạy kèm 1:1 (Online / Offline)  
> **Thời lượng:** 100 phút  
> **Học liệu sử dụng:**
> - Slide 3D tương tác: [buoi-06-sap-xep-va-bo-loc.html](buoi-06-sap-xep-va-bo-loc.html) (20 trạm)
> - Bộ 4 phiếu bài tập (không gợi ý đáp án):
>   - Phiếu tổng hợp: [buoi-06-bai-tap.html](buoi-06-bai-tap.html)
>   - 🟢 Cơ bản: [buoi-06-bai-tap-2.html](buoi-06-bai-tap-2.html)
>   - 🟡 Vận dụng: [buoi-06-bai-tap-3.html](buoi-06-bai-tap-3.html)
>   - 🔴 Khó: [buoi-06-bai-tap-4.html](buoi-06-bai-tap-4.html)
> - **Sản phẩm tại lớp:** Quản lý Bảng Xếp hạng Thành tích Lớp 7A (`Bang_Xep_Hang_7A_[TenEm]`)

---

## I. TỔNG QUAN PHÂN BỔ THỜI LƯỢNG (100 PHÚT)

| Chặng | Trạm trên Slide | Thời lượng | Trọng tâm sư phạm | Hoạt động chính |
| :--- | :--- | :---: | :--- | :--- |
| **1. Khởi động & Tình huống** | Trạm 1 – 3 | 12 phút | Ôn `MAX/MIN` (Buổi 04–05); Đặt vấn đề bảng 40 bạn | Tìm Top 3 lớp, lọc riêng Tổ 2, tìm bạn `< 7.0` |
| **2. Sort an toàn & Sort nhiều cấp** | Trạm 4 – 6 | 23 phút | Tránh lệch dòng khi Sort 1 cột; Sort 2 cấp | SVG Trạm 4, tích `Data has header row`, xếp Tổ ↑ → Điểm ↓ |
| **3. Filter & Thực hành Sandbox** | Trạm 7 – 9 | 23 phút | 3 kiểu lọc (Giá trị, Điều kiện, Màu sắc) | HS thao tác **Sandbox Trạm 9** + bấm `⚠️ Demo Sort lệch dòng` |
| **4. Filter Views & Dự án tại lớp** | Trạm 10 – 16 | 27 phút | Làm việc nhóm với Filter Views; Sản phẩm thật | Thử thách 13–14; tạo Bảng Xếp hạng Lớp + 2 Filter Views |
| **5. Quiz 10 câu, Tổng kết & Giao BTVN** | Trạm 17 – 19 | 15 phút | Củng cố, chấm nhanh, hé lộ Buổi 07 (`IF`) | Thi 10 câu Quiz Trạm 18, giao bài tập phân hóa 3 mức độ |

---

## II. KỊCH BẢN CHI TIẾT & LỜI THOẠI GIÁO VIÊN (TEACHER SCRIPT)

### CHẶNG 1: KHỞI ĐỘNG & TÌNH HUỐNG THỰC TẾ (00–12 PHÚT · TRẠM 1–3)

1. **Trạm 1–2 (Khởi động & Mục tiêu):**
   - Hỏi nhanh: *"Ở Buổi 04 em dùng hàm gì để biết điểm cao nhất lớp?"* (`MAX`). *"Thế nếu cô muốn xếp lại tên cả 40 bạn từ cao xuống thấp và chỉ hiện riêng Tổ 2 thì `MAX` có làm được không?"*
2. **Trạm 3 (Đặt vấn đề):**
   - Giới thiệu 2 công cụ quản trị bảng tính mạnh mẽ: **Sort (Sắp xếp)** và **Filter (Bộ lọc)**.

---

### CHẶNG 2: SORT AN TOÀN & SORT NHIỀU CẤP (12–35 PHÚT · TRẠM 4–6)

1. **Trạm 4 (SVG Tai nạn Sort lệch dòng):**
   - **Điểm nhấn bắt buộc:** *"Chỉ cần quên chọn cột Họ tên rồi bấm Sort cột Điểm, bạn Minh An sẽ bị ghép nhầm điểm `9.5` của bạn Thảo Chi! Gặp lỗi này phải bấm ngay `Ctrl + Z`!"*
2. **Trạm 5–6 (Sort cơ bản & Sort nhiều cấp):**
   - Phân biệt `A → Z` (tăng dần) và `Z → A` (giảm dần) cho Chữ, Số và Ngày tháng.
   - Cho HS đọc to 4 bước Sort nhiều cấp ở Trạm 6, nhấn mạnh ô tích **`Data has header row`** để giữ nguyên hàng tiêu đề trên cùng.

---

### CHẶNG 3: FILTER & SANDBOX TƯƠNG TÁC (35–58 PHÚT · TRẠM 7–9)

1. **Trạm 7–8 (SVG Nút phễu `▽` & 3 kiểu lọc):**
   - Chỉ rõ dấu hiệu nhận biết đang lọc: **số dòng đổi màu xanh dương & nhảy cóc**, biểu tượng `▽` đổi thành `▼`.
   - Giới thiệu 3 kiểu lọc: **Theo giá trị (Checkboxes)**, **Theo điều kiện (`>=`, `<`, chứa chữ)**, và **Theo màu sắc (Fill/Text color)**.
2. **Trạm 9 (Thực hành trực tiếp trên Sandbox — Bảng Xếp Hạng Lớp 7A):**
   - Giao quyền chuột cho HS thao tác theo thứ tự:
     1. Bấm `↓ Điểm giảm` để tìm Top 3 lớp (Chi `9.5`, Khánh `9.1`, Hà `8.9`).
     2. Bấm `🔀 Sort 2 cấp (Tổ ↑ → Điểm ↓)` để kiểm chứng từng tổ tự xếp hạng bên trong.
     3. Lọc dropdown **Tổ** → `Tổ 2`, sau đó lọc **Điều kiện** → `Điểm ≥ 8.5` (chỉ ra số dòng xanh dương!).
     4. Bấm `⚠️ Demo Sort lệch dòng` để tận mắt thấy cảnh báo ghép sai điểm — sau đó bấm `↺ Đặt lại`.

---

### CHẶNG 4: FILTER VIEWS & DỰ ÁN TẠI LỚP (58–85 PHÚT · TRẠM 10–16)

1. **Trạm 10–14 (Filter Views, Bẫy ẩn dòng & 2 Thử thách nhanh):**
   - Giải thích rõ: làm nhóm trên cùng 1 file Google Sheets phải dùng **`Filter Views`** (`Data ➔ Change view ➔ Create filter view`) để không làm đổi màn hình người khác.
   - Trấn an bẫy tâm lý "mất dữ liệu" khi lọc (chỉ ẩn tạm thời, bấm `Select all` hoặc `Remove filter` là hiện lại đủ).
   - Cho HS làm miệng **Trạm 13** & **Trạm 14** (dùng `👁️ Hiện tất cả` / `↺ Ẩn lại`).
2. **Trạm 15–16 (Dự án tại lớp — 20 phút trên Google Sheets thật):**
   - HS mở `sheets.new`, tạo tệp `Bang_Xep_Hang_7A_[TenEm]`.
   - Nhập 10 học sinh × 3 tổ, tô màu 3 mức xếp loại, đóng băng dòng tiêu đề (`Freeze 1 row`), thực hiện Sort 2 cấp và tạo 2 Filter Views (*Top Giỏi ≥ 8.5* và *Cần hỗ trợ < 7.0*).
   - **GV nghiệm thu:** Kiểm tra thoát Filter View vẫn còn đủ 10 bạn và thứ tự Sort 2 cấp chuẩn xác.

---

### CHẶNG 5: QUIZ 10 CÂU, TỔNG KẾT & GIAO BTVN (85–100 PHÚT · TRẠM 17–19)

1. **Trạm 18 (Trắc nghiệm 10 câu):**
   - Cho HS tự chọn cả 10 câu. Nếu sai câu nào, bấm trực tiếp vào **ô số bị đỏ** trên thanh `1–10` để giảng lại nhanh.
2. **Trạm 19 & Trạm 17 (Tổng kết & Giao bài tập phân hóa):**
   - Hé lộ Buổi 07: *Tư duy Logic với Hàm `IF`, `AND`, `OR`*.
   - Giao BTVN tùy năng lực:
     - Mọi HS: [buoi-06-bai-tap.html](buoi-06-bai-tap.html) (Phiếu tổng hợp).
     - HS cần củng cố: [buoi-06-bai-tap-2.html](buoi-06-bai-tap-2.html) (🟢 Cơ bản).
     - HS nắm vững: [buoi-06-bai-tap-3.html](buoi-06-bai-tap-3.html) (🟡 Vận dụng).
     - HS khá/giỏi: [buoi-06-bai-tap-4.html](buoi-06-bai-tap-4.html) (🔴 Khó — 3 Filter Views + hàm B04–05).

---

## III. CHECKLIST CHUẨN BỊ CỦA GIÁO VIÊN TRƯỚC BUỔI HỌC
- [ ] Mở sẵn Slide [buoi-06-sap-xep-va-bo-loc.html](buoi-06-sap-xep-va-bo-loc.html) và bộ 4 Phiếu bài tập Buổi 06.
- [ ] Xem lại bài kiểm tra tổng hợp Buổi 01–04 hoặc bài tập Buổi 05 của học sinh.
