# KỊCH BẢN GIẢNG DẠY 1:1 — BUỔI 04: BỘ 5 HÀM KINH ĐIỂN (`SUM`, `AVERAGE`, `MAX`, `MIN`, `COUNT`)

> **Khóa học:** Kỹ năng Bảng tính thông minh & Tư duy dữ liệu với Google Sheets (GĐ3 — 12 buổi)  
> **Đối tượng:** Học sinh THCS (11–15 tuổi)  
> **Hình thức:** Dạy kèm 1:1 (Online / Offline)  
> **Thời lượng:** 100 phút  
> **Học liệu sử dụng:**
> - Slide 3D tương tác: [buoi-04-bo-5-ham-kinh-dien.html](buoi-04-bo-5-ham-kinh-dien.html) (20 trạm)
> - Phiếu bài tập thực hành: [buoi-04-bai-tap.html](buoi-04-bai-tap.html) (5 chủ đề + Rubric 30 điểm)
> - **Sản phẩm tại lớp:** Bảng Tổng kết Điểm Học kỳ Lớp 7A (`Tong_Ket_Diem_HK1_[TenEm]`)

---

## I. TỔNG QUAN PHÂN BỔ THỜI LƯỢNG (100 PHÚT)

| Chặng | Trạm trên Slide | Thời lượng | Trọng tâm sư phạm | Hoạt động chính |
| :--- | :--- | :---: | :--- | :--- |
| **1. Khởi động & Đặt vấn đề** | Trạm 1 – 3 | 12 phút | Ôn Buổi 03 (`=`, Fill Handle); Vì sao cần Hàm | So sánh cộng tay 8 môn vs gọi hàm `=SUM(B3:I3)` |
| **2. Cú pháp & Bộ 5 Hàm + `COUNTA`** | Trạm 4 – 7 | 23 phút | Cấu trúc `=TÊN_HÀM(Vùng)`, dấu `:`, 5 hàm vàng | Giải phẫu SVG, phân biệt `AVERAGE` vs `AVG`, `COUNT` vs `COUNTA` |
| **3. AutoSum `Σ` & Thực hành Sandbox** | Trạm 8 – 10 | 23 phút | Thao tác 1 chạm `Σ`, chọn vùng `Range`, phím `Tab` | HS gõ `=SUM(C3:F3)` trên **Sandbox Trạm 9**, kéo Fill Handle, soi công thức |
| **4. Bẫy dữ liệu, Bắt lỗi & Dự án tại lớp** | Trạm 11 – 16 | 27 phút | Bẫy Ô trống vs Số `0`; 4 lỗi hàm; Làm sản phẩm | Test nút `🧪 Đổi ô Tin Dũng`, Thử thách 13–14, làm Bảng điểm thật trên Google Sheets |
| **5. Quiz 10 câu, Tổng kết & Giao BTVN** | Trạm 17 – 19 | 15 phút | Củng cố kiến thức, chấm Rubric, hé lộ Buổi 05 | Thi 10 câu Quiz Trạm 18, hướng dẫn [buoi-04-bai-tap.html](buoi-04-bai-tap.html) |

---

## II. KỊCH BẢN CHI TIẾT & LỜI THOẠI GIÁO VIÊN (TEACHER SCRIPT)

### CHẶNG 1: KHỞI ĐỘNG & TÌNH HUỐNG THỰC TẾ (00–12 PHÚT · TRẠM 1–3)

1. **Trạm 1–2 (Khởi động & Mục tiêu):**
   - Nhắc nhanh kiến thức Buổi 03: *"Buổi trước mình học quy tắc nào đứng đầu mọi công thức?"* (HS đáp: Dấu `=`).
   - Giới thiệu mục tiêu hôm nay: mở khóa **Bộ 5 Hàm kinh điển** để tính toán cả bảng điểm chỉ trong vài giây.
2. **Trạm 3 (Đặt vấn đề — Vì sao cần Hàm?):**
   - **Lời thoại gợi ý:**
     > *"Giả sử cuối kỳ em phải tính tổng điểm 8 môn cho 40 bạn trong lớp. Nếu dùng cách Buổi 03 là `=B3+C3+D3+E3+F3+G3+H3+I3`, em thấy có vấn đề gì?"*  
     > *(Chờ HS trả lời: dài, dễ gõ sót, không tìm nổi điểm cao nhất/thấp nhất của 40 bạn).*  
     > *"Chính xác! Hôm nay mình sẽ gọi 'đội trợ lý' tên là **Hàm (Function)** — chỉ cần gõ `=SUM(B3:I3)` là xong trong 0.01 giây!"*

---

### CHẶNG 2: CÚ PHÁP CHUẨN & BỘ 5 HÀM + `COUNTA` (12–35 PHÚT · TRẠM 4–7)

1. **Trạm 4 (Giải phẫu cú pháp hàm — SVG):**
   - Chỉ lần lượt 4 phần trên hình SVG: `=` (bắt buộc) → `SUM` (tên hàm, không phân biệt hoa/thường) → `(` ... `)` → `B3:F3` (dấu `:` nghĩa là **"từ ... đến ..."**).
2. **Trạm 5 (`SUM` & `AVERAGE`):**
   - Giải thích `=SUM(C3:F3)` và `=AVERAGE(C3:F3)`.
   - **Điểm nhấn bắt buộc:** Cảnh báo học sinh không gõ tắt `=AVG(...)` vì Google Sheets chỉ hiểu `AVERAGE` (gõ `AVG` sẽ báo `#NAME?`).
3. **Trạm 6 (`MAX` & `MIN`):**
   - Hỏi HS: *"Nếu muốn tìm Thủ khoa điểm cao nhất lớp hay môn điểm thấp nhất cần ôn lại, em gọi hàm gì?"* → Chốt `MAX` / `MIN`, nhấn mạnh máy tự bỏ qua chữ và ô trống.
4. **Trạm 7 (`COUNT` vs `COUNTA` — Trọng tâm hay nhầm):**
   - Cùng HS đọc bảng `C3:C7` (`9.5`, `8.0`, `"Nghỉ thi"`, `(Ô trống)`, `7.0`):
     > *"Đố em: `=COUNT(C3:C7)` ra mấy? Còn `=COUNTA(C3:C7)` ra mấy?"*
   - Chốt quy tắc nhớ nhanh: **`COUNT` chỉ đếm SỐ** (ra `3`), **`COUNTA` (Count All) đếm MỌI Ô CÓ DỮ LIỆU** kể cả chữ (ra `4`).

---

### CHẶNG 3: AUTOSUM `Σ` & SANDBOX TƯƠNG TÁC (35–58 PHÚT · TRẠM 8–10)

1. **Trạm 8 (Nút AutoSum `Σ`):**
   - Giới thiệu biểu tượng `Σ` trên thanh công cụ và mẹo gõ `=SU` rồi bấm phím `Tab` để tự hoàn tất tên hàm.
2. **Trạm 9 (Thực hành trực tiếp trên Sandbox — Bảng Tổng kết Điểm):**
   - Chuyển quyền chuột/màn hình cho HS thao tác theo 4 bước trên Sandbox:
     1. Gõ `=SUM(C3:F3)` vào ô `G3` → bấm `✓ Áp dụng` (hoặc nhấn `Enter`).
     2. Bấm `⬇️ Kéo Fill Handle (Tổng & TB)` để xem cột Tổng (`G`) và Điểm TB (`H`) tự điền.
     3. Bấm `📊 Tính MAX / MIN / COUNT / COUNTA` để hiện dòng thống kê lớp ở dòng 8.
     4. Cho HS bấm nút `+ / −` tăng giảm điểm của bất kỳ bạn nào, rồi bấm `👁️ Soi công thức (Ctrl+~)` để kiểm tra lại công thức ẩn bên dưới.
   - *Lưu ý:* Chưa bấm nút `🧪 Đổi ô Tin Dũng` vội — để dành sang Trạm 11 (hoặc bấm thử ngay khi giảng Trạm 11!).
3. **Trạm 10 (Bí kíp chọn vùng `Range`):**
   - Phân biệt nhanh `=SUM(C3:F3)` (cộng liên tục 4 ô) vs `=SUM(C3,F3)` (chỉ cộng 2 ô đầu cuối).

---

### CHẶNG 4: BẪY DỮ LIỆU, BẮT LỖI & DỰ ÁN TẠI LỚP (58–85 PHÚT · TRẠM 11–16)

1. **Trạm 11 (Bẫy Ô Trống vs Số `0`):**
   - Giảng tình huống bạn Minh nghỉ ốm môn Tin: để trống → chia 3 (`9.0`); nhập `0` → chia 4 (`6.75`).
   - Quay nhanh lại **Sandbox Trạm 9** (hoặc dùng nút nhảy Trạm 9), bấm `🧪 Đổi ô Tin Dũng` xoay vòng `"Nghỉ"` → `(Trống)` → `Số 0` để HS tận mắt thấy Điểm TB của Dũng tụt từ `7.0` xuống `5.3` và `COUNT` tăng từ `4` lên `5`!
2. **Trạm 12–14 (4 Lỗi hay gặp & 2 Thử thách nhanh):**
   - Điểm qua 4 lỗi `#NAME?`, `#ERROR!`, `#DIV/0!`, ra `0` khi dùng `COUNT` cho cột chữ.
   - Cho HS làm miệng **Trạm 13 (Đoán kết quả)** và **Trạm 14 (Bác sĩ Sửa Hàm)**; GV bấm từng nút `👁️ Xem đáp án` / `🩺 Chẩn đoán` để xác nhận (dùng `👁️ Hiện tất cả` / `↺ Ẩn lại` nếu muốn ôn lại nhanh).
3. **Trạm 15–16 (Phím tắt & Dự án tại lớp — 20 phút thực hành trên Google Sheets thật):**
   - HS mở `sheets.new`, tạo tệp `Tong_Ket_Diem_HK1_[TenEm]`.
   - Nhập bảng 6 học sinh × 4 môn (có 1 ô `"Nghỉ"` giống bảng mẫu), viết `SUM`, `AVERAGE` (làm tròn `0.0`), và 4 dòng thống kê `MAX`, `MIN`, `COUNT`, `COUNTA`.
   - **GV nghiệm thu:** Bấm `Ctrl + ~` kiểm tra công thức thật trên bài của HS và thử sửa 1 con số bất kỳ để kiểm chứng toàn bảng tự cập nhật.

---

### CHẶNG 5: QUIZ 10 CÂU, TỔNG KẾT & GIAO BTVN (85–100 PHÚT · TRẠM 17–19)

1. **Trạm 18 (Trắc nghiệm 10 câu):**
   - Cho HS tự đọc và chọn đáp án cả 10 câu.
   - Nếu câu nào HS chọn sai (dot đỏ), sau khi xong 10 câu GV bấm trực tiếp vào **ô số câu bị đỏ** trên thanh `1–10` để giảng lại nhanh câu đó.
2. **Trạm 19 & Trạm 17 (Tổng kết & Giao bài tập về nhà):**
   - Chốt lại 5 hàm kinh điển + `COUNTA`.
   - Hé lộ Buổi 05: *"Khi kéo Fill Handle mà ô tham chiếu bị trượt sai thì làm sao giữ cố định? Buổi sau mình học **Khóa ô bằng `$` và phím `F4`**!"*
   - Mở [buoi-04-bai-tap.html](buoi-04-bai-tap.html), hướng dẫn HS làm **5 chủ đề** (đặc biệt là 6 câu gõ nhanh tự chấm ở Chủ đề 1 và bảng Rubric 30 điểm).

---

## III. CHECKLIST CHUẨN BỊ CỦA GIÁO VIÊN TRƯỚC BUỔI HỌC
- [ ] Mở sẵn tab Slide [buoi-04-bo-5-ham-kinh-dien.html](buoi-04-bo-5-ham-kinh-dien.html) và Phiếu bài tập [buoi-04-bai-tap.html](buoi-04-bai-tap.html).
- [ ] Kiểm tra kết quả bài tập về nhà Buổi 03 của học sinh (đặc biệt phần dấu `=` và Fill Handle).
- [ ] Chuẩn bị sẵn `sheets.new` để demo nhanh nếu cần đối chiếu giữa Sandbox trên slide và Google Sheets thật.
