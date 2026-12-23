# Một mùa thương
Trang thiệp Giáng sinh bằng HTML, CSS và JavaScript thuần. Mở index.html để dùng, hoặc chạy `python3 -m http.server 8000` trong thư mục dự án.

Triển khai toàn bộ thư mục trên GitHub Pages, Netlify hoặc Vercel dưới dạng website tĩnh, không cần build. Tạo link chia sẻ từ địa chỉ đã triển khai để người nhận truy cập được.

Lời chúc dùng UTF-8 và Base64url trong fragment của URL, không có cơ sở dữ liệu. Đây là cách biểu diễn nội dung, không bảo mật nội dung. Ai có link đều có thể đọc. Ảnh HTTPS được tải từ dịch vụ người gửi lựa chọn. Nên dùng URL ảnh công khai, ổn định. Google Fonts là tùy chọn và có font hệ thống dự phòng.

QR được tạo tại máy bằng qrcode-generator 1.4.4 (MIT, bản quyền trong vendor/qrcode.js). Link quá dài có thể vượt dung lượng QR, khi đó dùng nút sao chép link. Nhạc được tổng hợp bằng Web Audio sau thao tác của người dùng. Hiệu ứng tuyết tôn trọng thiết lập giảm chuyển động.

Có thể chọn ảnh trực tiếp từ thiết bị. Trình duyệt nén ảnh thành JPEG nhỏ và đặt ảnh trong link thiệp, không tải ảnh lên máy chủ. Link chứa ảnh có thể dài và vượt dung lượng QR, khi đó hãy dùng nút sao chép link. Trang thử tự phát file `assets/christmas-music.mp3` do người dùng cung cấp ngay khi tải. Nếu trình duyệt chặn tự phát có tiếng, nhạc bắt đầu ở tương tác đầu tiên. Nút nhạc cho phép tạm dừng và phát tiếp.

Người gửi có thể phối 6 kiểu nền (rừng thông, đỏ nhung, đêm tuyết, trời sao, quả đỏ, kem ấm) với 3 bố cục (vòm cổ điển, bưu thiếp, khung lễ hội). Lựa chọn được lưu trong link và hiển thị giống bản xem trước khi người nhận mở thiệp. Link cũ vẫn dùng bố cục vòm cổ điển.

## Lưu ảnh vào Cloudinary

Trang có thể tải ảnh lên Cloudinary để link thiệp chỉ chứa URL ảnh. Tạo tài khoản Cloudinary, lấy **Cloud name**, tạo **unsigned upload preset** cho image và cấu hình asset folder `photo`. Nên giới hạn định dạng và kích thước ảnh trong preset. Điền `cloudName` và `uploadPreset` vào `config.js`, sau đó đẩy thay đổi lên GitHub Pages. Không đưa API secret vào trang.

Trang hiện đã cấu hình Cloudinary. Khi tạo thiệp có ảnh, ảnh được tải lên dịch vụ và link thiệp chỉ giữ URL ảnh. Các link thiệp cũ có ảnh nhúng vẫn mở được. Preset unsigned có thể bị người khác sử dụng vì thông tin cấu hình xuất hiện trong mã trang công khai. Theo dõi lượt sử dụng Cloudinary và tắt preset nếu thấy tải lên bất thường.
