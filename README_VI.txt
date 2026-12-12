ALPHA HUB – BẢN ĐỒNG BỘ SCRIPT DÙNG CHUNG

BẢN NÀY ĐÃ SỬA:
- Danh sách Script được tải từ API chung khi mở trang.
- Danh sách tự đồng bộ mỗi 15 giây khi trang đang mở, và đồng bộ lại khi quay lại tab/trang.
- Admin chỉ được báo đăng thành công sau khi máy chủ ghi dữ liệu thành công.
- Xóa Script cũng cập nhật kho chung; các thiết bị khác sẽ nhận thay đổi ở lần đồng bộ kế tiếp.
- API kiểm tra thông tin Admin ở phía máy chủ trước khi cho phép đăng/xóa.
- Giao diện và các chức năng ALPHA Hub khác được giữ nguyên.

BẮT BUỘC ĐỂ CHẠY ĐỒNG BỘ THỰC TẾ:
1. Đưa TOÀN BỘ nội dung thư mục này lên project Vercel (không chỉ tải index.html).
2. Trong Vercel, vào Storage, tạo Blob Store và kết nối với project.
3. Kiểm tra project có Environment Variable BLOB_READ_WRITE_TOKEN. Nếu chưa có, thêm token do Blob Store cấp.
4. Redeploy project sau khi kết nối Blob/thiết lập biến môi trường.
5. Mở website đã deploy. Admin cần đăng xuất rồi đăng nhập lại một lần để phiên mới có thông tin xác thực API.

KIỂM TRA:
- Mở website ở thiết bị/trình duyệt A, đăng nhập Admin và đăng một Script.
- Mở cùng domain ở thiết bị/trình duyệt B (không dùng chung localStorage). Script phải xuất hiện sau khi tải trang hoặc tối đa khoảng 15 giây.
- Nếu API báo 503, Blob chưa kết nối đúng. Nếu báo 401, đăng xuất và đăng nhập lại tài khoản Admin.

LƯU Ý BẢO MẬT:
Các mã xác thực Admin cũ của dự án vốn được nhúng trong HTML phía trình duyệt. Bản này thêm kiểm tra tại API để ngăn tài khoản thường gọi API trực tiếp, nhưng không thể coi các hash nhúng công khai là bí mật chống lại người cố tình phân tích mã nguồn. Muốn bảo mật Admin thực sự cần chuyển đăng nhập sang xác thực máy chủ và thay đổi thông tin đăng nhập cũ.
