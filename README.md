# Đồ án Mạng Cảm Biến (ELE1421) - Nhận diện âm thanh giao thông trên Edge Impulse

##  Thông tin sinh viên
* **Họ và tên:** Nguyễn Trung Tín
* **Mã số sinh viên:** N23DCCI071
* **Lớp:** D23CQCI01-N
* **Giảng viên hướng dẫn:** TS. Hồ Nhựt Minh
* **Học viện:** Học viện Công nghệ Bưu chính Viễn thông (PTIT) - Cơ sở TP. Hồ Chí Minh

---

##  Tổng quan đề tài
Đề tài tập trung xây dựng một mô hình TinyML phân loại âm thanh giao thông đô thị nhằm ứng dụng cho các hệ thống giám sát hoặc thiết bị hỗ trợ người tham gia giao thông. Mô hình trích xuất đặc trưng bằng kỹ thuật **Mel-Spectrogram (MFE)** và phân loại thông qua mạng nơ-ron tích chập **(CNN)**, chạy mô phỏng thời gian thực bằng cấu trúc **WebAssembly** trực tiếp trên trình duyệt máy tính.

### Thông số tập dữ liệu (Dataset)
* **Tổng số mẫu:** 250 mẫu âm thanh dạng sóng `.wav` (Thời lượng 1000ms/mẫu, Tần số lấy mẫu 16000 Hz, Kênh Mono).
* **Cân bằng dữ liệu:** 5 nhãn âm thanh, mỗi nhãn có chính xác 50 mẫu (Không bị lệch dữ liệu).
* **Danh sách 5 nhãn:** `coi_o_to`, `ken_xe_may`, `chuong_xe_dap`, `coi_canh_sat`, `noise`.
* **Tỷ lệ phân chia:** 80% Training Data (200 mẫu) / 20% Testing Data (50 mẫu).

---

##  Kết quả huấn luyện mô hình
* **Độ chính xác (Validation Accuracy):** 97.5%
* **Hàm mất mát (Loss):** 0.14
* **Độ trễ xử lý tín hiệu số (DSP Latency):** 150 ms
* **Bộ nhớ RAM đỉnh ước tính (Peak RAM Usage):** 20 KB
* **Mô hình tối ưu hóa:** Quantized (INT8) tối ưu cho các dòng vi điều khiển hiệu năng thấp.

---

##  Liên kết dự án Edge Impulse
Giảng viên có thể truy cập và kiểm chứng trực tiếp toàn bộ pipeline thiết kế, tập dữ liệu cũng như ma trận nhầm lẫn (Confusion Matrix) của dự án công khai tại đây:
--> **[Dự án Edge Impulse - Traffic Audio Classification](https://studio.edgeimpulse.com/public/1018593/live)**

---

## 📁 Cấu Trúc Kho Lưu Trữ
- `NguyenTrungTin_final_cuoiky.docx`: File báo cáo tiểu luận hoàn chỉnh (48 trang).
- `NguyenTrungTin_slide_cuoiky.pptx`: Slide thuyết trình cuối kỳ phục vụ báo cáo vấn đáp.
- `edge_impulse_wasm_deployment.zip`: Thư viện mã nguồn WebAssembly được đóng gói từ mô hình 1D CNN trên Edge Impulse.
