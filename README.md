# VN-IPHENO-ARDS

Phần mềm chọn mẫu và nhập liệu cho nghiên cứu kiểu hình viêm (inflammatory subphenotype) ở người bệnh ARDS.

## Thành phần
- `index.html`: toàn bộ ứng dụng trong một file (sàng lọc chọn mẫu, nhập mẫu theo D0–D28, tự đọc PDF, tính APACHE II, SOFA, CCI, mô hình parsimonious IL-8/Protein C/HCO₃, nối với AI-CLARITY, thống kê, in phiếu).

## Dữ liệu
- Ứng dụng **không lưu dữ liệu trên máy chủ**. Dữ liệu được ghi vào `data_records.xlsx` và folder hồ sơ bệnh nhân **trên máy người dùng** (File System Access API, cần Chrome/Edge).
- Repository này **chỉ chứa mã nguồn**. Không đưa file Excel, PDF, ảnh hay folder bệnh nhân lên đây (`.gitignore` đã chặn).

## Sử dụng
Mở `index.html` bằng Chrome/Edge, bấm **🔗 Kết nối data_records.xlsx** và **📁 Kết nối thư mục Data**.
