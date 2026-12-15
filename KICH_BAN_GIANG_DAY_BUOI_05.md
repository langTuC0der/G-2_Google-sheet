# KỊCH BẢN GIẢNG DẠY 1:1 — BUỔI 05: ĐỊA CHỈ TƯƠNG ĐỐI & TUYỆT ĐỐI (`$` VÀ PHÍM `F4`)

> **Khóa học:** Kỹ năng Bảng tính thông minh & Tư duy dữ liệu với Google Sheets (GĐ3 — 12 buổi)  
> **Đối tượng:** Học sinh THCS (11–15 tuổi)  
> **Hình thức:** Dạy kèm 1:1 (Online / Offline)  
> **Thời lượng:** 100 phút  
> **Học liệu sử dụng:**
> - Slide 3D tương tác: [buoi-05-dia-chi-tuong-doi-tuyet-doi.html](buoi-05-dia-chi-tuong-doi-tuyet-doi.html) (20 trạm)
> - Bộ 4 phiếu bài tập (không gợi ý công thức):
>   - Phiếu tổng hợp: [buoi-05-bai-tap.html](buoi-05-bai-tap.html)
>   - 🟢 Cơ bản: [buoi-05-bai-tap-2.html](buoi-05-bai-tap-2.html)
>   - 🟡 Vận dụng: [buoi-05-bai-tap-3.html](buoi-05-bai-tap-3.html)
>   - 🔴 Khó: [buoi-05-bai-tap-4.html](buoi-05-bai-tap-4.html)
> - **Sản phẩm tại lớp:** Bảng Quy đổi Ngoại tệ & Tính Giảm giá (`Quy_Doi_Ngoai_Te_[TenEm]`)

---

## I. TỔNG QUAN PHÂN BỔ THỜI LƯỢNG (100 PHÚT)

| Chặng | Trạm trên Slide | Thời lượng | Trọng tâm sư phạm | Hoạt động chính |
| :--- | :--- | :---: | :--- | :--- |
| **1. Khởi động & Tai nạn Fill Handle** | Trạm 1 – 3 | 12 phút | Ôn Fill Handle (Buổi 03–04); Đặt vấn đề trượt ô | Quan sát `=B5*C2` bị ra `0` & `#VALUE!` khi kéo xuống |
| **2. Bản chất `$`, Phím `F4` & Hỗn hợp** | Trạm 4 – 8 | 23 phút | Quy tắc "`$` đứng trước gì khóa cái đó", 4 vòng lặp `F4` | Giải phẫu SVG ổ khóa `$`, bài toán tính `%` tránh `#DIV/0!` |
| **3. Thực hành Sandbox Quy đổi & Giảm giá** | Trạm 9 – 11 | 23 phút | So sánh kéo khi quên `$` vs có `$`; Công thức giảm giá | HS bấm `⚠️ Kéo thử khi QUÊN $` rồi sửa bằng `🔒 F4` trên **Sandbox Trạm 9** |
| **4. Bắt lỗi, Thử thách & Dự án tại lớp** | Trạm 12 – 16 | 27 phút | 4 lỗi quên/nhầm `$`; Làm sản phẩm thật | Làm miệng Trạm 13–14; tạo Bảng Quy đổi + Tỷ trọng `%` trên Google Sheets |
| **5. Quiz 10 câu, Tổng kết & Giao BTVN** | Trạm 17 – 19 | 15 phút | Củng cố kiến thức, giao bài tập phân hóa 3 mức độ | Thi 10 câu Quiz Trạm 18, chọn bài tập Cơ bản/Vận dụng/Khó |

---

## II. KỊCH BẢN CHI TIẾT & LỜI THOẠI GIÁO VIÊN (TEACHER SCRIPT)

### CHẶNG 1: KHỞI ĐỘNG & TAI NẠN FILL HANDLE (00–12 PHÚT · TRẠM 1–3)

1. **Trạm 1–2 (Khởi động & Mục tiêu):**
   - Nhắc lại Buổi 04: *"Khi kéo Fill Handle từ dòng 3 xuống dòng 4, công thức `=SUM(C3:F3)` tự đổi thành gì?"* (HS: `=SUM(C4:F4)`).
   - Giới thiệu bài mới: *"Đó là **Địa chỉ Tương đối**. Hôm nay mình sẽ xem lúc nào tính năng tự nhảy đó lại gây 'tai nạn' và cách dùng chiếc ổ khóa `$` để trị nó!"*
2. **Trạm 3 (Tình huống Quy đổi USD):**
   - **Lời thoại gợi ý:**
     > *"Ô `C2` đang giữ Tỷ giá `25.000 ₫`. Bạn An viết `=B5*C2` ở dòng 5 rồi kéo xuống dòng 6, 7. Theo em dòng 6 máy sẽ tự đổi thành `=B6*` gì?"*  
     > *(Chờ HS phát hiện: thành `=B6*C3` — mà `C3` là ô trống nên ra `0`, còn `C4` là chữ nên ra `#VALUE!`!).*

---

### CHẶNG 2: BẢN CHẤT Ổ KHÓA `$`, PHÍM `F4` & ĐỊA CHỈ HỖN HỢP (12–35 PHÚT · TRẠM 4–8)

1. **Trạm 4–5 (SVG Trượt ô vs Khóa `$C$2`):**
   - Khắc sâu quy tắc vàng: **"`$` đứng trước chữ `C` ➔ khóa Cột `C`; `$` đứng trước số `2` ➔ khóa Dòng `2`."**
2. **Trạm 6 (Phím thần kỳ `F4`):**
   - Cho HS thực hành nhẩm 4 vòng lặp của phím `F4`: `C2` → `$C$2` → `C$2` → `$C2` → `C2`.
   - Nhắc mẹo laptop: nếu bấm `F4` bị chỉnh độ sáng màn hình thì bấm `Fn + F4`.
3. **Trạm 7 (Địa chỉ Hỗn hợp `$A3` & `B$2`):**
   - Giải thích nhanh bằng ví dụ Bảng cửu chương: muốn kéo cả ngang lẫn dọc bằng 1 công thức duy nhất thì phải khóa cột cho tiêu đề hàng (`$A3`) và khóa dòng cho tiêu đề cột (`B$2`). *(Nếu HS khá/giỏi, giao thêm Bài tập 4 mức Khó cuối buổi).*
4. **Trạm 8 (Bài toán Tính Tỷ trọng `%` & `#DIV/0!`):**
   - Nhấn mạnh: 90% lỗi `#DIV/0!` khi học sinh làm báo cáo tỷ trọng là do viết `=D3/D7` mà quên khóa mẫu số `$D$7`.

---

### CHẶNG 3: THỰC HÀNH SANDBOX & QUY TẮC 3 GIÂY (35–58 PHÚT · TRẠM 9–11)

1. **Trạm 9 (Sandbox Quy đổi & Giảm giá):**
   - Chuyển quyền cho HS thao tác 4 bước ngay trên Slide:
     1. Bấm **⚠️ Kéo thử khi QUÊN $** để tận mắt thấy dòng 6 ra `0 ₫` và dòng 7 báo `#VALUE!`.
     2. Bấm **🔒 Bấm F4** (hoặc tự gõ `=B5*$C$2`) → bấm `✓ Áp dụng`.
     3. Bấm **⬇️ Kéo chuẩn với $C$2 & $E$2** để hoàn thiện cả cột Giá VNĐ và Thực trả.
     4. Bấm `+ / −` ở hai ô tham số `C2` (Tỷ giá) và `E2` (Giảm giá) để kiểm chứng cả bảng nhảy số tức thì; bấm **👁️ Soi công thức (Ctrl+~)** để quan sát `$C$2` và `$E$2` đứng im ở mọi dòng.
2. **Trạm 10–11 (Quy tắc 3 giây & Công thức Giảm giá):**
   - Chốt câu hỏi phân biệt nhanh: *"Ô nằm cùng dòng với kết quả ➔ thả tự do. Ô dùng chung cho cả bảng (Tỷ giá, Thuế, Giảm giá, Tổng) ➔ khóa `$`!"*
   - Ôn lại công thức giảm giá `=C5*(1-$E$2)` (nhớ cặp ngoặc `()`).

---

### CHẶNG 4: BẮT LỖI, THỬ THÁCH & DỰ ÁN TẠI LỚP (58–85 PHÚT · TRẠM 12–16)

1. **Trạm 12–14 (4 lỗi hay gặp & 2 Thử thách nhanh):**
   - Đặc biệt lưu ý lỗi số 3: **khóa nhầm cả ô dữ liệu từng dòng** (`=$B$5*$C$2`) khiến cả bảng ra 1 số giống hệt nhau.
   - Cho HS làm miệng **Trạm 13 (Đoán công thức sau khi kéo)** và **Trạm 14 (Bác sĩ Sửa khóa `$`)**; GV dùng nút `👁️ Xem đáp án` / `🩺 Chẩn đoán` để chốt.
2. **Trạm 15–16 (Dự án tại lớp — 20 phút trên Google Sheets thật):**
   - HS mở `sheets.new`, tạo tệp `Quy_Doi_Ngoai_Te_[TenEm]`.
   - Tạo 2 ô tham số ở hàng 2 (`C2 = 25000`, `E2 = 10%`), 5 món đồ công nghệ, cột Giá VNĐ, cột Thực trả, dòng Tổng (`SUM`) và cột Tỷ trọng `%` (`=D5/$D$10`).
   - **GV nghiệm thu:** Thử sửa `C2` thành `26000` và `E2` thành `20%`, đồng thời bấm `Ctrl + ~` kiểm tra xem HS có dùng đúng `F4` không.

---

### CHẶNG 5: QUIZ 10 CÂU, TỔNG KẾT & GIAO BTVN (85–100 PHÚT · TRẠM 17–19)

1. **Trạm 18 (Trắc nghiệm 10 câu):**
   - Cho HS trả lời 10 câu. Nếu sai câu nào, bấm vào ô số câu bị đỏ trên thanh `1–10` để giảng lại ngay.
2. **Trạm 19 & Trạm 17 (Tổng kết & Giao bài tập phân hóa):**
   - Chốt lại 3 loại địa chỉ: Tương đối (`C2`), Tuyệt đối (`$C$2`), Hỗn hợp (`$A3` / `B$2`).
   - Hé lộ Buổi 06: *Sắp xếp (Sort) & Bộ lọc (Filter)*.
   - Giao BTVN tùy theo năng lực HS sau buổi học:
     - Mọi HS: [buoi-05-bai-tap.html](buoi-05-bai-tap.html) (Phiếu tổng hợp).
     - HS cần củng cố: thêm [buoi-05-bai-tap-2.html](buoi-05-bai-tap-2.html) (🟢 Cơ bản).
     - HS nắm vững: [buoi-05-bai-tap-3.html](buoi-05-bai-tap-3.html) (🟡 Vận dụng).
     - HS khá/giỏi: thử sức thêm [buoi-05-bai-tap-4.html](buoi-05-bai-tap-4.html) (🔴 Khó — Bảng cửu chương 10×10).

---

## III. CHECKLIST CHUẨN BỊ CỦA GIÁO VIÊN TRƯỚC BUỔI HỌC
- [ ] Mở sẵn Slide [buoi-05-dia-chi-tuong-doi-tuyet-doi.html](buoi-05-dia-chi-tuong-doi-tuyet-doi.html) và bộ Phiếu bài tập Buổi 05.
- [ ] Kiểm tra phím `F4` trên máy học sinh (nếu dùng laptop, nhắc trước tổ hợp `Fn + F4`).
- [ ] Chấm nhanh bài tập Buổi 04 của học sinh trước khi vào bài mới.
