# An Sâm · Sổ đơn hàng — Hướng dẫn cài đặt (10 phút)

App nhập đơn trên điện thoại. Mỗi đơn được ghi thẳng vào tab **"Khách hàng | Tổng hợp chi tiết"** trong file Google Sheet hiện tại, đúng các cột đang dùng (Năm, Tháng, Ngày, Tên, Tên hàng, Giá niêm yết, SL, Thành tiền, Thanh toán, Loại, Giá nhập, Lợi nhuận…). Tab "Doanh Thu - Lợi nhuận" và các công thức cũ vẫn chạy như trước.

## Trước khi bắt đầu
- **Nên thử trên bản sao trước:** File → Tạo bản sao, cài app lên bản sao, nhập thử 2–3 đơn, xem dòng mới có đúng cột không. Ổn rồi mới cài lên file thật.

## Bước 1 — Dán code
1. Mở Google Sheet → menu **Tiện ích mở rộng → Apps Script**.
2. Trong file `Code.gs`: xoá hết nội dung cũ, dán toàn bộ nội dung file **Code.gs**.
3. Bấm dấu **+** cạnh "Tệp" → **HTML** → đặt tên đúng là `Index` (không gõ đuôi .html) → dán toàn bộ nội dung file **Index.html**.
4. Trong `Code.gs`, đổi dòng `PIN: '1234'` thành mã của bạn (ví dụ `'2580'`). Để `''` nếu không cần mã.
5. Bấm 💾 **Lưu**.

## Bước 2 — Kiểm tra
1. Chọn hàm **kiemTra** ở thanh trên cùng → bấm **Chạy** → cấp quyền (Xem lại quyền → chọn tài khoản → Nâng cao → Đi tới… → Cho phép).
2. Mở **Nhật ký thực thi**: phải thấy "Dòng tiêu đề: 2", số dòng đơn khoảng 370, và từng cột được ghép đúng chữ cái (ví dụ `K ← product`, `O ← total`).

## Bước 3 — Triển khai thành web app
1. **Triển khai → Tùy chọn triển khai mới** → biểu tượng ⚙ → **Ứng dụng web**.
2. *Thực thi với tư cách:* **Tôi**. *Người có quyền truy cập:* **Bất kỳ ai có Tài khoản Google** (hoặc **Bất kỳ ai** nếu người nhà không dùng Gmail; khi đó nhớ đặt PIN).
3. Bấm **Triển khai** → copy **URL ứng dụng web**.

## Bước 4 — Đưa ra màn hình điện thoại
- Mở URL bằng Chrome (Android) hoặc Safari (iPhone) → menu **Thêm vào màn hình chính**. App sẽ có biểu tượng riêng như app thật.
- Gửi URL cho người nhà cùng nhập đơn. Họ nhập PIN một lần, app sẽ nhớ.

## Khi sửa code về sau
Mỗi lần sửa `Code.gs` hoặc `Index`: **Triển khai → Quản lý các bản triển khai → ✏ → Phiên bản: Phiên bản mới → Triển khai**. URL giữ nguyên.

## App ghi gì vào sheet
| Chọn trong app | Cột "Thanh toán" | Cột "Loại" |
|---|---|---|
| Chuyển khoản | Yes | Bank |
| Tiền mặt | Yes | Cash |
| Chưa trả | No | (trống) |
| Biếu tặng | Biếu tặng | (trống) |

- Cột A ghi "Xong", STT tự tăng, "Số ngày mua" tự đếm số ngày khách đã mua.
- Mỗi sản phẩm trong đơn là 1 dòng (giống cách bạn đang nhập).
- Ghi chú / Mua cho ai / Vấn đề sức khoẻ ghi ở dòng đầu tiên của đơn.
- Nếu ô Tổng giá nhập / Lợi nhuận / STT / Số ngày mua đã có công thức kéo sẵn, app giữ công thức đó.

## Cách app tính thống kê
- **Doanh thu** = tổng Thành tiền, **không tính** đơn Biếu tặng (Biếu tặng hiện riêng theo giá nhập).
- **Lượt mua** = số cặp (ngày, khách) khác nhau.
- **Còn nợ** = các dòng có Thanh toán là "No"/"Chưa".
- Danh sách sản phẩm và giá tự lấy từ lần bán gần nhất trong sheet. Muốn đổi giá: sửa giá ở đơn mới, hoặc thêm "Sản phẩm khác".

## Gặp lỗi?
- *"Không tìm thấy tab…"*: tên tab bị đổi → sửa `SHEET_NAME` trong `Code.gs`.
- *"Dữ liệu trong sheet đã thay đổi"*: ai đó vừa sửa sheet → bấm nút ↻ tải lại trên app.
- Mở app thấy dòng "Bản dùng thử" → bạn đang mở file Index.html trực tiếp, không phải qua URL web app.
