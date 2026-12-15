# pccc-kiem-tra

Web app kiểm tra bình chữa cháy theo kệ – Tòa nhà Phước Thành.

- Giao diện: `index.html` (GitHub Pages). Quét QR bằng camera, ghi Đạt/Không đạt, tổng quan, phiếu khắc phục.
- Dữ liệu: Google Sheet riêng tư, nhận qua Google Apps Script (biến `API` trong `index.html`). Kho này chỉ chứa giao diện, không chứa dữ liệu.
- Link QR: `?ke=MÃ_KỆ` mở kệ để kiểm tra; `?v=tq&ke=MÃ_KỆ` mở tổng quan và đánh dấu vị trí kệ.

## An ninh cổng: nhập xuất VT-TB (`an-ninh/`)

Web app cho bảo vệ cổng dự án theo dõi nhập, xuất vật tư thiết bị theo quy trình 6 bước (giấy đủ chữ ký, chụp ảnh, kiểm 3 bên, xe ra, rà soát).

- Giao diện: `an-ninh/index.html`. Link QR dán ở cổng: `an-ninh/?da=MÃ_DỰ_ÁN`.
- Biến `API` để trống thì app chạy chế độ thử (lưu trên máy). Dán URL Apps Script vào `API` để nối Google Sheet.
- `an-ninh/Code.gs`: API Apps Script. Script Properties: `SHEET_ID`, `FOLDER_ID`, tùy chọn `PIN_TNAT`. Chạy hàm `caiDat` một lần để tạo tab `DuAn` và `Phieu`.
- Ảnh lưu trên Drive theo `Dự án/Năm/Tháng`, tên file có ngày giờ, NHAP/XUAT, biển số; thư mục này có thể đồng bộ về NAS.
