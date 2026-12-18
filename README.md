# Văn Phòng Kế Toán Chibi

Web game học định khoản kế toán theo hệ thống tài khoản Thông tư 200/2014/TT-BTC, giao diện chibi cartoon.

Bạn là nhân viên một văn phòng dịch vụ kế toán. Khách hàng mang chứng từ đến quầy (hóa đơn GTGT, phiếu thu, phiếu chi, giấy báo Nợ/Có, bảng lương, phiếu kế toán...). Nhiệm vụ của bạn:

1. **Đọc chứng từ** và xác định nghiệp vụ.
2. **Định khoản** các dòng Nợ / Có với tài khoản và số tiền đúng. Tổng Nợ phải bằng tổng Có mới ghi sổ được.
3. **Đối chiếu sổ sách** cuối ngày: tìm chênh lệch giữa sổ tiền gửi và sao kê ngân hàng, ghi bút toán điều chỉnh.
4. Xem **bảng cân đối số phát sinh** và nhận sao.

## Nội dung

| Ngày | Doanh nghiệp | Chủ đề |
|---|---|---|
| 1 | Tiệm bánh Mây | Góp vốn, rút tiền, mua NVL/CCDC, tạm ứng, vay, bán hàng |
| 2 | Xưởng gỗ Tùng Lâm | Bán chịu, giá vốn, thu nợ, mua TSCĐ, chi phí, thanh toán tạm ứng |
| 3 | Nhà sách Bảo An | Lương, trích bảo hiểm, khấu hao, kết chuyển xác định kết quả |

## Chạy game

Không cần cài đặt: mở `index.html` bằng trình duyệt. Có thể bật GitHub Pages (Settings → Pages → branch `main`) để chơi online.

## Công nghệ

Một file HTML/CSS/JavaScript thuần, nhân vật chibi vẽ bằng SVG, âm thanh bằng Web Audio API. Tiến độ lưu trong `localStorage` của trình duyệt.
