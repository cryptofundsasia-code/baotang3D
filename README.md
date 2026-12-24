# Bảo tàng Văn hóa Sông Cửu Long

Mô phỏng kiến trúc bằng WebGL 2 từ hai bảng phối cảnh tham khảo. Kích thước ước lượng. Sảnh trưng bày thuyền và cảnh quan là diễn giải minh họa, không dùng để thi công.

## Mở mô hình

[Tải mã nguồn](https://github.com/cryptofundsasia-code/baotang3D/archive/refs/heads/main.zip), giải nén và mở **index.html** bằng Chrome, Edge hoặc Firefox có tăng tốc đồ họa. Trang chạy ngoại tuyến, không cần cài thư viện.

- Chọn Mặt sông, Góc nghiêng, Trên cao hoặc Sảnh thuyền. Bấm lại tên góc để đặt lại máy ảnh.
- Kéo để xoay, cuộn hoặc chụm hai ngón để thay đổi khoảng cách.
- Thử Ban ngày, Hoàng hôn và Đêm. Nút ↓ lưu khung hình PNG không kèm giao diện.

## Chỉnh sửa

Trong index.html, hàm `roof` xác định đường cong hệ lam, `boat` tạo thuyền và `view` đặt máy ảnh. Hàm `draw` kết xuất cảnh đối xứng qua mặt nước khi góc nhìn hoặc ánh sáng thay đổi. Shader mặt nước lấy mẫu ảnh phản chiếu theo thời gian.

Bản tương tác sử dụng vật liệu và ánh sáng xấp xỉ để chạy thời gian thực. Không chứa ảnh phối cảnh AI hoặc bản vẽ gốc.
