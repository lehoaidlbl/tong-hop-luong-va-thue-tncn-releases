# Tổng hợp Tiền lương & Thuế TNCN

Ứng dụng Windows gọn nhẹ hỗ trợ tổng hợp tiền lương, bình quân 6 tháng / cả năm, quyết toán **Thuế TNCN** (tự động đọc biểu mẫu ERP `IN 05- THU NHẠP` và bảng lương `BANTINH`) và in / xuất **Phiếu xác nhận số liệu (Phụ lục 2)**.

> **© 2026 Phạm Lê Hoài · Điện lực Bảo Lạc**
> Kho này chỉ lưu các bản phát hành chính thức (**Releases**). Toàn bộ dữ liệu Excel được xử lý 100% cục bộ ngay trên máy tính người dùng, không gửi lên mạng.

---

## Tải về phiên bản mới nhất

Truy cập mục [**Releases (mới nhất)**](https://github.com/lehoaidlbl/tong-hop-luong-va-thue-tncn-releases/releases/latest) để tải:

- **`TongHopLuong-Setup-vX.Y.Z.exe`** *(Khuyên dùng)* — Bộ cài Windows siêu nhẹ (~2.5 MB), không cần cài Node.js, không hiện cửa sổ CMD đen, tự tạo icon Desktop & Start Menu.
- **`TongHopLuong-Portable-vX.Y.Z.zip`** — Bản chạy ngay không cần cài đặt (giải nén là dùng, vẫn tự cập nhật tại chỗ).
- **`TongHopLuong-AppUpdate-vX.Y.Z.zip`** & **`checksums.sha256.txt`** — Gói cập nhật tự động dùng nội bộ khi bấm **Cập nhật ngay** trong ứng dụng.

---

## Sắp xếp thư mục dữ liệu khuyên dùng

Đặt các thư mục Excel ngay cạnh file `TongHopLuong.exe` để ứng dụng tự động quét mỗi khi mở:

```text
TongHopLuong/
 ├── TongHopLuong.exe
 ├── 2025/                     ← Bảng lương tháng năm 2025
 ├── 2026/                     ← Bảng lương tháng năm 2026 (thêm 2027/, 2028/... tùy ý)
 ├── Bieu-mau-ERP/             ← Biểu mẫu ERP (IN 05- THU NHẠP) từng tháng
 ├── Don-vi-cu/                ← (Tùy chọn) Bảng lương đơn vị cũ cho nhân sự chuyển về
 └── Chi tiet thue TNCN.xlsx   ← (Tùy chọn) Bổ sung Bộ phận / Email cho Phiếu XN
```

---

## Tự động cập nhật

- Khi có phiên bản mới trên GitHub Releases, góc trên bên phải ứng dụng tự hiện thông báo **`Có phiên bản mới vX.Y.Z — Xem thay đổi / Cập nhật ngay`**.
- Ấn **Cập nhật ngay** → ứng dụng tự tải, kiểm tra mã băm SHA-256 và giải nén đè đúng thư mục chương trình (`app/`).
- Toàn bộ file bảng lương, biểu mẫu ERP, Đơn vị cũ và cấu hình thuế của bạn được **giữ nguyên 100%**.

> **Lưu ý Windows SmartScreen (lần đầu):** Vì file `.exe` chưa gắn chứng chỉ ký số thương mại, lần đầu mở bộ cài trên máy mới nếu thấy màn hình xanh Windows Defender SmartScreen, chọn **More info → Run anyway** một lần duy nhất.
