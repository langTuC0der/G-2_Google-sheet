# Buổi 06: Sắp Xếp (Sort) & Bộ Lọc Dữ Liệu (Filter) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng trọn bộ học liệu chuẩn GĐ3 cho **Buổi 06: Sắp xếp (Sort) & Bộ lọc dữ liệu (Filter)** với sản phẩm thực hành **Quản lý Bảng Xếp hạng Thành tích Lớp**, kèm kiểm thử và deploy lên GitHub Pages (`langTuC0der/G-2_Google-sheet`).

**Architecture:** Giữ nguyên kiến trúc Zero-Dependency HTML5/CSS3/Vanilla JS + `assets/js/impress.js` của Buổi 04–05. Slide 3D gồm 20 trạm không gian 3D với `#overviewBanner` cố định ngoài `#impress` (đã sửa triệt để bug thoát `#overview` ở Buổi 04) và Sandbox mô phỏng trực tiếp thao tác Sort/Filter ngay trên dữ liệu bảng xếp hạng lớp.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript, SVG inline, `impress.js`, Markdown, GitHub Pages (`main` & `gh-pages`).

**Spec:** [GĐ3/PM_Google_Sheets_THCS.md](../../PM_Google_Sheets_THCS.md) (dòng Buổi 06) và chuẩn thiết kế từ Buổi 04–05.

## Global Constraints
- **Zero-Dependency:** Chỉ tham chiếu `assets/js/impress.js` cục bộ, không dùng CDN ngoài.
- **Chuẩn không gian & HUD (từ Buổi 04–05):** Đúng 20 thẻ `.step` khớp 1–1 với 20 `<option>` trong `#stationJumpSelect` và mảng `stations`; `#overviewBanner` đặt ngoài `#impress` và đồng bộ `location.hash` trong `impress:stepenter`.
- **Chính sách phiếu bài tập:** **Không gợi ý công thức / không lộ sẵn bước giải chi tiết** trong 4 phiếu bài tập — chỉ nêu yêu cầu nghiệp vụ, dữ liệu đầu vào và kết quả mong đợi để học sinh tự thao tác.
- **Ngôn ngữ & đối tượng:** Tiếng Việt tự nhiên, phù hợp học sinh THCS (11–15 tuổi), dạy 1:1 thời lượng 100 phút.
- **Bảo mật & deploy:** Commit vào repo `GĐ3` (`git@github.com:langTuC0der/G-2_Google-sheet.git`) và đẩy đồng bộ lên cả `main` và `gh-pages`.

## Review Focus
1. **Lệch dòng khi Sort sai:** Nếu chỉ chọn 1 cột điểm rồi bấm Sort thay vì chọn cả bảng hoặc dùng Filter, tên học sinh và điểm bị ghép sai — cần minh họa trực quan trong SVG/Trạm 4 và nút demo trong Sandbox Trạm 9.
2. **Mất/ẩn dữ liệu khi Filter:** Học sinh thường hoảng tưởng bị xóa mất dữ liệu khi lọc — cần nhấn mạnh dấu hiệu nhận biết (số dòng màu xanh/nhảy cóc, biểu tượng phễu `▽` đổi hình) và cách **Clear Filter / Reset**.
3. **Sắp xếp sai thứ tự khi tiêu đề lẫn vào dữ liệu:** Phải nhắc luôn tích **"Data has header row"** trong `Sort range → Advanced range sorting options`.
4. **Filter Views vs Filter thường:** Khi làm việc nhóm trên cùng 1 file Google Sheets, dùng `Create a filter` làm màn hình bạn khác cũng bị lọc theo; phải dùng `Filter views` để xem riêng.
5. **Đồng bộ liên kết & kiểm đếm:** Sau khi tạo xong 6 file mới, toàn bộ `href` chéo giữa Slide, 4 Phiếu bài tập, `index.html` (`6 / 12`), và `README.md` phải trỏ đúng tên file tồn tại.

---

## File Structure

| Hành động | Đường dẫn | Trách nhiệm |
| :--- | :--- | :--- |
| Create | `GĐ3/buoi-06-sap-xep-va-bo-loc.html` | Slide bài giảng 3D Impress.js (20 trạm, 2 SVG, Sandbox Sort & Filter tương tác, 2 Thử thách `Hiện tất cả / Ẩn lại`, Quiz 10 câu, Drawer Giáo án 100p). |
| Create | `GĐ3/buoi-06-bai-tap.html` | Phiếu bài tập tổng hợp 5 chủ đề (6 câu tự kiểm tra tư duy Sort/Filter, thực hành Bảng Xếp hạng Lớp, bắt bệnh thao tác, Rubric 30 điểm tự cộng). |
| Create | `GĐ3/buoi-06-bai-tap-2.html` | 🟢 Mức Cơ bản: Sắp xếp & Lọc danh sách sách/điểm cơ bản (1 cấp Sort + Filter giá trị). |
| Create | `GĐ3/buoi-06-bai-tap-3.html` | 🟡 Mức Vận dụng: Quản lý Bảng Xếp hạng Lớp (Sort 2 cấp: Tổ tăng dần → Điểm TB giảm dần + Lọc điều kiện & màu sắc). |
| Create | `GĐ3/buoi-06-bai-tap-4.html` | 🔴 Mức Khó: Hệ thống Filter Views đa góc nhìn cho CLB / Ban cán sự (kết hợp `SUM`, `AVERAGE`, `COUNT` và kiểm chứng lỗi Sort lệch dòng). |
| Create | `GĐ3/KICH_BAN_GIANG_DAY_BUOI_06.md` | Kịch bản giảng dạy 1:1 (100 phút, 5 chặng, lời thoại mẫu bám sát Trạm 1–19, hướng dẫn demo Sandbox và checklist chuẩn bị). |
| Modify | `GĐ3/index.html` | Đổi thống kê `5 / 12` → `6 / 12`, mở khóa Buổi 06 với 4 nút `Bài tập 1`, `🟢 Cơ bản`, `🟡 Vận dụng`, `🔴 Mức Khó`. |
| Modify | `GĐ3/README.md` | Thêm dòng Buổi 06 với đầy đủ liên kết. |

---

### Task 1: Slide Bài Giảng 3D (`buoi-06-sap-xep-va-bo-loc.html`)

**Files:**
- Create: `GĐ3/buoi-06-sap-xep-va-bo-loc.html`

**Nội dung 20 trạm không gian 3D:**
1. `step-intro` (dark): **Sắp Xếp (Sort) & Bộ Lọc Dữ Liệu (Filter)** — giới thiệu 3 phần.
2. `step-goals`: Mục tiêu 100 phút (Tư duy tổ chức dữ liệu & Kỹ năng thao tác).
3. `step-situation`: Tình huống 40 bạn lớp 7A — tìm Top 3 điểm cao nhất và lọc riêng học sinh Tổ 2 cần kèm thêm.
4. `step-sort-trap-svg`: **SVG minh họa** Tai nạn Sort 1 cột làm lệch dòng dữ liệu (Nguyễn An bị ghép nhầm điểm của Trần Bảo) vs Sort cả bảng đúng chuẩn.
5. `step-sort-basic`: Sort A→Z / Z→A cho Số, Chữ, Ngày tháng (phân biệt `Sort sheet` vs `Sort range`).
6. `step-sort-multi`: Sort nhiều cấp (`Advanced range sorting options` + tích `"Data has header row"`): ví dụ **Tổ (A→Z) → Điểm TB (Z→A)**.
7. `step-filter-svg`: **SVG minh họa** Biểu tượng phễu `▽` (Create a Filter), số dòng chuyển màu xanh khi đang lọc và cơ chế **chỉ ẩn tạm thời, không xóa dữ liệu**.
8. `step-filter-types`: 3 cách lọc quyền năng: **Theo giá trị (Checkboxes)**, **Theo điều kiện (Condition: `>`, `<`, chứa chữ...)**, **Theo màu sắc (Color)**.
9. `step-sandbox`: **Interactive Sandbox — Bảng Xếp Hạng Thành Tích Lớp 7A** (8 học sinh, 4 cột: Tổ, Họ tên, Điểm TB, Xếp loại/Màu trạng thái):
   - Nút Sort: `↑ Điểm TB tăng`, `↓ Điểm TB giảm`, `🔀 Sort 2 cấp (Tổ ↑ → Điểm ↓)`.
   - Dropdown Filter theo **Tổ** (`Tất cả`, `Tổ 1`, `Tổ 2`, `Tổ 3`) và ô lọc **Điều kiện điểm** (`Tất cả`, `≥ 8.5`, `< 7.0`).
   - Nút `⚠️ Demo Sort lệch dòng` để học sinh tận mắt thấy thảm họa ghép sai tên-điểm!
   - Nút `↺ Đặt lại bảng` và thanh trạng thái hiển thị *"Đang hiện X / 8 học sinh"*.
10. `step-filter-views`: So sánh `Create a Filter` (lọc chung, ảnh hưởng bạn cùng file) vs `Filter Views` (chế độ xem riêng, không làm phiền ai).
11. `step-hidden-rows`: Bẫy kinh điển: *Dữ liệu không biến mất khi lọc* — cách nhận biết dòng bị ẩn (số dòng nhảy `2 → 5 → 8`) và cách xóa bộ lọc (`Select all` / `Turn off filter`).
12. `step-common-errors`: 4 lỗi hay gặp (quên `"Data has header row"`, Sort 1 cột lệch dữ liệu, quên tắt Filter sau khi xem, bấm Filter thường khi làm nhóm).
13. `step-challenge-1`: Thử thách nhanh 1 (Đoán kết quả sau khi Sort 2 cấp / Filter) có nút `👁️ Hiện tất cả` / `↺ Ẩn lại`.
14. `step-challenge-2`: Thử thách nhanh 2 (Bác sĩ Sửa Lỗi Sort & Filter) có nút `👁️ Hiện tất cả` / `↺ Ẩn lại`.
15. `step-tips`: Combo mẹo chuyên nghiệp (Tạo Filter bằng nút phễu, đóng băng dòng tiêu đề, đặt tên Filter Views theo mục đích).
16. `step-class-project`: Dự án tại lớp: **Quản lý Bảng Xếp hạng Thành tích Lớp 7A** (10 học sinh, 3 tổ, Sort 2 cấp, tạo 2 Filter Views: *Top Giỏi ≥ 8.5* và *Cần hỗ trợ < 6.5*).
17. `step-homework`: Giới thiệu bộ 4 phiếu bài tập Buổi 06.
18. `step-quiz`: Trắc nghiệm 10 câu (dot `1–10` bấm nhảy câu + nút `↺ Làm lại`).
19. `step-summary` (dark): Tổng kết Buổi 06 & hé lộ Buổi 07 (*Tư duy Logic với Hàm `IF`, `AND`, `OR`*).
20. `overview`: Toàn cảnh 3D (kết hợp `#overviewBanner` cố định).

- [ ] **Step 1:** Tạo `GĐ3/buoi-06-sap-xep-va-bo-loc.html` đầy đủ 20 trạm, CSS/HUD chuẩn Buổi 05, 2 SVG sắc nét, Sandbox Sort & Filter tương tác, Quiz 10 câu và Drawer Giáo án.
- [ ] **Step 2:** Chạy script Python xác nhận đủ 20 `.step` khớp 1–1 với 20 `<option>` và tất cả liên kết cục bộ tồn tại.

---

### Task 2: Bộ 4 Phiếu Bài Tập Phân Hóa (Không Gợi Ý Đáp Án)

**Files:**
- Create: `GĐ3/buoi-06-bai-tap.html` (Phiếu tổng hợp 5 chủ đề + Rubric 30đ tự cộng)
- Create: `GĐ3/buoi-06-bai-tap-2.html` (🟢 Cơ bản: Sắp xếp & Lọc danh sách Top điểm / Sách yêu thích)
- Create: `GĐ3/buoi-06-bai-tap-3.html` (🟡 Vận dụng: Bảng Xếp hạng Thành tích Lớp — Sort 2 cấp & Lọc điều kiện/màu sắc)
- Create: `GĐ3/buoi-06-bai-tap-4.html` (🔴 Khó: Đa góc nhìn `Filter Views` + tích hợp `SUM`, `AVERAGE`, `COUNT`, phân tích sai lệch Sort 1 cột)

- [ ] **Step 1:** Tạo `buoi-06-bai-tap.html` (gồm 6 câu luyện chọn đúng tính năng/điều kiện tự chấm, checklist sản phẩm chính, bảng bắt bệnh Sort/Filter, và Rubric 30đ tự cộng).
- [ ] **Step 2:** Tạo `buoi-06-bai-tap-2.html`, `buoi-06-bai-tap-3.html`, `buoi-06-bai-tap-4.html` theo đúng bảng màu và thanh tiến độ của Buổi 04–05, **không để lộ đáp án/công thức**.

---

### Task 3: Kịch Bản Giảng Dạy 1:1 (100 Phút)

**Files:**
- Create: `GĐ3/KICH_BAN_GIANG_DAY_BUOI_06.md`

- [ ] **Step 1:** Viết kịch bản 5 chặng khớp 100% thời lượng Drawer Giáo án trong slide (`00–12p`, `12–35p`, `35–58p`, `58–85p`, `85–100p`), kèm lời thoại mẫu, cách demo lỗi Sort lệch dòng trên Sandbox Trạm 9, nghiệm thu dự án lớp và checklist chuẩn bị.

---

### Task 4: Cập Nhật Cổng GĐ3, Kiểm Thử & Deploy GitHub Pages

**Files:**
- Modify: `GĐ3/index.html`
- Modify: `GĐ3/README.md`

- [ ] **Step 1:** Cập nhật `index.html` (`6 / 12` buổi sẵn sàng + mở khóa Buổi 06 với `slide`, `homework`, `homework2/3/4` và nhãn `🟢 Cơ bản`, `🟡 Vận dụng`, `🔴 Mức Khó`) và `README.md`.
- [ ] **Step 2:** Chạy kiểm tra tự động tất cả link, số lượng trạm, và xác nhận `grep` không còn gợi ý đáp án lộ liễu trong phiếu bài tập.
- [ ] **Step 3:** Commit và push lên cả `main` và `gh-pages` của repo `GĐ3`.
