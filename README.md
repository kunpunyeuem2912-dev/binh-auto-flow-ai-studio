# BÌNH AUTO FLOW AI STUDIO

Website tiền kỳ sản xuất video AI, giao diện tiếng Việt, tối ưu cho điện thoại và iPad.

## Chức năng đang hoạt động
- Quản lý dự án cục bộ bằng localStorage.
- Kết nối Gemini API để viết kịch bản.
- Kết nối Gemini API để chia storyboard thành JSON phân cảnh.
- Lưu hồ sơ khóa nhân vật (có ảnh tham chiếu nhỏ) và khóa sản phẩm.
- Tạo prompt ảnh/video có chèn quy tắc nhất quán.
- Chuẩn bị lời thoại và tải TXT.
- Xuất/nhập dữ liệu dự án JSON.
- Video Studio kiểm tra cấu hình; chưa giả lập việc render video.

## Chạy thử
1. Giải nén thư mục.
2. Mở `index.html` bằng trình duyệt hoặc đưa toàn bộ thư mục lên dịch vụ host web tĩnh.
3. Vào **Cài đặt API**, nhập Gemini API key và model được tài khoản của bạn hỗ trợ.
4. Thử module AI viết kịch bản và Storyboard.

Có thể dùng GitHub Pages, Netlify hoặc Firebase Hosting để host giao diện tĩnh.

## Lưu ý bảo mật
Bản đầu tiên là prototype chạy phía trình duyệt. Gemini key được lưu trong localStorage, không an toàn cho website công khai. Không chia sẻ link có chứa key, không dùng key có quyền truy cập dữ liệu nhạy cảm. Trước khi mở công khai, cần chuyển gọi Gemini sang backend (Firebase Cloud Functions hoặc server riêng), đặt key trong biến môi trường và thêm xác thực người dùng.

## Tạo video và giọng nói
Website chưa tích hợp sẵn dịch vụ render video hoặc TTS. Mỗi nhà cung cấp có API endpoint, định dạng request, trạng thái job, tải file và chi phí khác nhau. Cần chọn nhà cung cấp và tài liệu API chính thức trước khi viết adapter. Không có dịch vụ nào được giả định là miễn phí hoặc không giới hạn.

## Cấu trúc
- `index.html` — giao diện và các màn hình.
- `styles.css` — giao diện responsive.
- `app.js` — logic, Gemini API, lưu dự án, prompt và import/export.
