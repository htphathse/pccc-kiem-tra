# pccc-kiem-tra

Web app kiểm tra bình chữa cháy theo kệ – Tòa nhà Phước Thành.

- Giao diện: `index.html` (GitHub Pages). Quét QR bằng camera, ghi Đạt/Không đạt, tổng quan, phiếu khắc phục.
- Dữ liệu: Google Sheet riêng tư, nhận qua Google Apps Script (biến `API` trong `index.html`). Kho này chỉ chứa giao diện, không chứa dữ liệu.
- Link QR: `?ke=MÃ_KỆ` mở kệ để kiểm tra; `?v=tq&ke=MÃ_KỆ` mở tổng quan và đánh dấu vị trí kệ.
