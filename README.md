# Bảo tàng Văn hóa Sông Cửu Long

Mô phỏng kiến trúc bằng WebGL 2 từ hai bảng phối cảnh tham khảo. Kích thước ước lượng. Sảnh trưng bày thuyền và cảnh quan là diễn giải minh họa, không dùng để thi công.

## Mở mô hình

[Tải mã nguồn](https://github.com/cryptofundsasia-code/baotang3D/archive/refs/heads/main.zip), giải nén và mở **index.html** bằng Chrome, Edge hoặc Firefox có tăng tốc đồ họa. Trang chạy ngoại tuyến, không cần cài thư viện.

- Chọn Mặt sông, Góc nghiêng, Trên cao, Sảnh thuyền, Cổng chính, Chân lam hoặc Vườn dừa. Bấm lại tên góc để đặt lại máy ảnh.
- Kéo để xoay, cuộn hoặc chụm hai ngón để thay đổi khoảng cách.
- Thử Ban ngày, Hoàng hôn và Đêm. Nút ↓ lưu khung hình PNG không kèm giao diện.

## Vườn dừa

Chọn **Vườn dừa** và **Ban ngày** để so sánh cây thân đơn với cụm ba thân. Hai bên và phía sau bảo tàng có 18 cây đơn và 11 cụm ba cây. Tám cây sát bờ sử dụng nhiều lá chét và có buồng quả. Cây phía xa có ít chi tiết hơn để giảm tải đồ họa.

Hàm `palm` dựng thân, tàu lá và lá chét bằng lưới tam giác. Hàm `grove(x,z,h,triple,near)` đặt vị trí và chiều cao thân. Chọn `triple=true` cho cụm ba thân và `near=true` cho mẫu cận cảnh.

## Hồ sơ vector

[Bản vẽ A-01](./Cuu-Long-A01.svg) gồm mặt đứng, mặt bằng mái, mặt cắt dọc và chi tiết chân lam. Mở bằng trình duyệt hoặc Inkscape để phóng to. Đặt SVG cùng thư mục với index.html để nút Bản vẽ hoạt động ngoại tuyến.

Mặt bằng và mặt đứng dùng đường tim của 51 lam theo hàm roof trước khi cắt tại cửa. Kích thước, mặt cắt và liên kết mang tính minh họa. Ba góc Cổng chính, Chân lam và Vườn dừa giới hạn góc quay để tập trung vào chi tiết.

## Chỉnh sửa

Trong index.html, hàm `roof` xác định đường cong hệ lam, `boat` tạo thuyền và `view` đặt máy ảnh. Hàm `draw` kết xuất cảnh đối xứng qua mặt nước khi góc nhìn hoặc ánh sáng thay đổi. Shader mặt nước lấy mẫu ảnh phản chiếu theo thời gian.

Bản tương tác sử dụng vật liệu và ánh sáng xấp xỉ để chạy thời gian thực. Không chứa ảnh phối cảnh AI hoặc bản vẽ gốc.
