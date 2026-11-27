# 🚀 PHÒNG THÍ NGHIỆM BIỂU MẪU: ĐOÁN – CHẠY – GIẢI THÍCH (FORM LAB 3D)
### Học liệu số tương tác phục vụ Hoạt động 2.2 – Tin học 12 (Kết nối tri thức)
**Bài 12: Tạo biểu mẫu | Chủ đề: Thiết kế trang web với HTML**

---

## 🌐 Trải nghiệm trực tiếp trên Web (GitHub Pages)
👉 **[Nhấn vào đây để mở Học liệu số tương tác](https://toiyeutinhoc238-sudo.github.io/hoatdong2.2bai12/)**

*(Học liệu hoạt động độc lập 100% không cần kết nối internet hay thư viện ngoài, có thể tải về mở bằng bất kỳ trình duyệt nào: Chrome, Edge, Cốc Cốc, Firefox, Safari).*

---

## 📌 Giới thiệu dự án
Học liệu tương tác **"Phòng thí nghiệm Biểu mẫu"** được thiết kế nhằm giải quyết triệt để rào cản học lập trình web thụ động (chỉ đọc code và chép lại) ở học sinh THPT. 

Áp dụng phương pháp sư phạm kiến tạo **POE (Predict – Observe – Explain / Đoán – Quan sát – Giải thích)** kết hợp **Thử nghiệm (Experiment)**, học sinh được đặt vào vai trò nhà nghiên cứu tại một phòng lab công nghệ 3D Sci-Fi Holographic:
1. **Đoán (Predict):** Dự đoán hành vi của trình duyệt trước khi chạy code. Các phương án trắc nghiệm được thiết kế gây nhiễu sâu dựa trên các hiểu lầm kinh điển của học sinh.
2. **Chạy (Run / Observe):** Nhấn nút kích hoạt trong buồng mô phỏng Shadow DOM để tận mắt chứng kiến trình duyệt hiển thị và dữ liệu `FormData` gửi đi trong thực tế.
3. **Giải thích (Explain):** Nhận phản hồi âm thanh (Web Audio API) tức thì kèm giải thích sư phạm trực quan phân tích bản chất cơ chế HTML.
4. **Thử nghiệm & Sửa lỗi (Experiment & Fix):** Trực tiếp chỉnh sửa mã nguồn, tương tác với biểu mẫu sống để củng cố kiến thức sâu sắc.

---

## 🧪 4 Chặng thí nghiệm cốt lõi

### 🔬 Chặng 1: Bí ẩn cặp đôi `<label>` & `<input>`
- **Mục tiêu:** Hiểu rõ cơ chế liên kết trợ năng giữa nhãn và ô nhập liệu thông qua cặp thuộc tính `for` (của `<label>`) và `id` (của `<input>`).
- **Thử nghiệm:** Bấm vào chữ nhãn "Họ và tên", quan sát con trỏ chuột tự động nhảy vào ô nhập liệu khi thuộc tính `for` khớp `id`.

### 🔄 Chặng 2: Biến hình hộp nhập liệu (Bảng 12.1 SGK tr.68)
- **Mục tiêu:** Khám phá sự thay đổi giao diện và cơ chế kiểm soát dữ liệu tự động của trình duyệt khi thay đổi giá trị thuộc tính `type`:
  - `text`, `password`, `email`, `number`, `date`, `color`, `checkbox`, `file`.
- **Thử nghiệm:** Bảng tra cứu tương tác nhanh Bảng 12.1, trực tiếp đổi `type` và quan sát hành vi validation của trình duyệt.

### 🔘 Chặng 3: Nút chọn một – "Một mất một còn" (Radio Button)
- **Mục tiêu:** Làm chủ nguyên lý gom nhóm nút chọn duy nhất thông qua thuộc tính `name` dùng chung và phân biệt dữ liệu gửi về server bằng thuộc tính `value`.
- **Thử nghiệm:** Phân tích bảng dữ liệu gửi đi (`FormData`) xem khi chọn "Nam" thì server nhận chuỗi ký tự nào.

### 🚑 Chặng 4: Phòng cấp cứu biểu mẫu (Sửa 3 lỗi kinh điển)
Học sinh vào vai "kỹ sư sửa lỗi", trực tiếp debug mã HTML của một biểu mẫu bị lỗi:
1. **Lỗi 1 (Cặp đôi lạc nhau):** Nhãn `<label for="username">` nhưng ô nhập liệu lại đặt `id="user"` -> Sửa thành `id="username"`.
2. **Lỗi 2 (Nhập sai kiểu):** Nhập mật khẩu nhưng lại dùng `type="text"` làm lộ thông tin -> Sửa thành `type="password"`.
3. **Lỗi 3 (Ai cũng thắng):** Hai nút radio chọn giới tính đặt tên khác nhau (`name="gioitinh_nam"` và `name="gioitinh_nu"`) khiến người dùng chọn được cả hai -> Sửa chung thành `name="gender"`.

> **Hệ thống gợi ý 3 tầng thông minh (Scaffolding):**
> - *Tầng 1 (Gợi ý nhẹ):* Nêu phạm vi dòng và thẻ gặp vấn đề.
> - *Tầng 2 (Gợi ý chi tiết):* Chỉ rõ thuộc tính và giá trị cần điều chỉnh.
> - *Tầng 3 (Lời giải hoàn chỉnh):* Mã HTML mẫu chuẩn xác để đối chiếu.

---

## 🌟 Điểm nổi bật về Thiết kế & Công nghệ

- 🛸 **Giao diện 3D Sci-Fi Holographic Laboratory:**
  - Sàn lưới 3D có chiều sâu phối cảnh (`perspective: 1200px`, `rotateX(68deg)`).
  - Cặp màn hình điều khiển cong 3D viền neon ánh xanh lục lam (Cyan `#00f2fe` & Electric Blue `#4facfe`).
  - Buồng phản ứng mô phỏng lõi `<form>` tương tác chuyển động theo vị trí con trỏ chuột.
- 🔊 **Hệ thống âm thanh Web Audio API ngoại tuyến (Zero external files):**
  - Âm thanh phản hồi trực tiếp bằng bộ tổng hợp dao động âm (`OscillatorNode`):
    - **Đúng:** Hợp âm 3 nốt tăng dần trong trẻo (C5 - E5 - G5).
    - **Sai:** Âm báo tần số trầm dạng cưa (Sawtooth).
    - **Hoàn thành phòng lab:** Chuỗi hợp âm Fanfare chiến thắng rộn rã.
  - Có công tắc bật/tắt âm thanh trên thanh công cụ.
- 🛡️ **Cô lập Shadow DOM an toàn:**
  - Form của học sinh chạy trong Shadow Root độc lập, ngăn ngừa xung đột ID và CSS với trang chính.
- ♿ **Đảm bảo tính tiếp cận (Universal Design for Learning - UDL):**
  - Chuyển đổi linh hoạt giữa giao diện **Phòng Lab Tối (Sci-Fi Dark Lab)** và **Lớp Học Sáng (Clean Light Mode)**.
  - Phím điều chỉnh cỡ chữ nhanh (A- / A / A+).
  - Nút tra cứu nhanh Bảng 12.1 SGK (modal tra cứu tích hợp sẵn).
- 📄 **Xuất phiếu kết quả học tập tự động:**
  - Tải về tệp báo cáo kết quả `.txt` định dạng UTF-8 (có BOM hiển thị tiếng Việt chuẩn xác trên Windows Notepad), ghi nhận điểm số, chi tiết từng chặng và đánh giá năng lực số.

---

## 📂 Cấu trúc thư mục repository
```text
├── index.html                   # Bản sao chính phục vụ GitHub Pages
├── phong-thi-nghiem-bieu-mau.html# Tệp học liệu số gốc (Single-file HTML/CSS/JS)
├── README.md                    # Tài liệu hướng dẫn sử dụng và thuyết minh sư phạm
├── .gitignore                   # Cấu hình bỏ qua các tệp không cần thiết
└── [Tài liệu học phần tham khảo] # Kế hoạch bài dạy và hồ sơ thiết kế bài tập A2.3
```

---

## 👨‍💻 Tác giả
- **Sinh viên:** Phan Phi Phú
- **Học phần:** Đào tạo điện tử & Ứng dụng (A2.3 - Thiết kế học liệu tương tác)
- **Môn học:** Tin học 12 – Bộ sách Kết nối tri thức với cuộc sống
