# 🤖 Hệ Thống AI Image Editor Tự Động (Telegram - n8n - Stability AI)

## 📖 Giới thiệu
Dự án này là một hệ thống tự động hóa hoàn chỉnh (Workflow) được xây dựng trên nền tảng **n8n**. Hệ thống cho phép người dùng tương tác với một Bot Telegram để gửi ảnh và yêu cầu chỉnh sửa, sau đó sử dụng sức mạnh của **Stability AI** để xử lý hình ảnh và tự động lưu trữ kết quả cuối cùng lên **Google Drive**.

Toàn bộ quá trình diễn ra xuyên suốt, không cần viết code (No-Code/Low-Code), tối ưu hóa trải nghiệm người dùng thông qua giao diện nhắn tin quen thuộc.

## ✨ Tính năng chính
* **Giao tiếp qua Telegram:** Người dùng chỉ cần gửi ảnh và kèm theo dòng lệnh (prompt) ngay trên ứng dụng Telegram.
* **Xử lý ảnh bằng AI (Image-to-Image):** Tích hợp API của Stability AI để phân tích và chỉnh sửa ảnh dựa trên văn bản tiếng Anh.
* **Tự động hóa lưu trữ đám mây:** Ảnh sau khi AI xử lý sẽ được tự động tải lên thư mục Google Drive của người dùng.
* **Webhook Real-time:** Xử lý dữ liệu ngay lập tức ngay khi có tin nhắn đến.

## ⚙️ Kiến trúc hệ thống (Workflow n8n)
Hệ thống bao gồm 4 Node chính được liên kết chặt chẽ:

1. **Telegram Trigger (Lễ tân):** * Lắng nghe sự kiện nhắn tin tới Bot.
   * Tiếp nhận tệp tin nhị phân (Binary Data - Ảnh) và trích xuất câu lệnh từ phần chú thích (`caption`).
2. **HTTP Request (Xử lý ảnh):**
   * Kết nối với API của Stability AI (`/generate/sd3`).
   * Gửi dữ liệu ảnh và `prompt` (nhận từ biến `{{ $('Telegram Trigger').item.json.message.text }}`) thông qua phương thức POST (multipart/form-data).
3. **Google Drive (Lưu trữ):**
   * Sử dụng chứng chỉ OAuth2 để xác thực.
   * Tải file ảnh (`data`) vừa được AI tạo ra lên không gian lưu trữ cá nhân.

## 🛠️ Yêu cầu cài đặt (Prerequisites)
Để hệ thống hoạt động, cần chuẩn bị các "Chìa khóa" (API Keys & Credentials) sau:
* **Telegram Bot Token:** Tạo từ `@BotFather` trên Telegram.
* **Stability AI API Key:** Tạo tài khoản và lấy khóa từ nền tảng nhà phát triển của Stability AI (Xác thực dạng Bearer Token).
* **Google OAuth2 Credentials:** * Client ID & Client Secret tạo từ Google Cloud Console.
   * Đã cấu hình Authorized redirect URIs trỏ về máy chủ n8n.
   * Đã cấp quyền truy cập (Scopes) cho Google Drive API.

## 🚀 Hướng dẫn sử dụng
1. Mở ứng dụng Telegram và tìm kiếm tên Bot của hệ thống.
2. Chọn một bức ảnh từ thư viện máy.
3. Ở ô **Thêm chú thích (Add a caption)**, nhập yêu cầu chỉnh sửa bằng **Tiếng Anh**.
   * *Ví dụ:* `make the skin 2 tones brighter` hoặc `turn this into cyberpunk style`.
4. Nhấn Gửi.
5. Đợi vài giây, hệ thống sẽ tự động xử lý và lưu bức ảnh kết quả vào Google Drive của bạn.

## 🐛 Các vấn đề đã giải quyết (Troubleshooting)
Trong quá trình phát triển, các kỹ thuật sau đã được áp dụng để giải quyết triệt để các lỗi hệ thống:
* **Khắc phục lỗi Google OAuth2 (400 Mismatch & 403 Access Denied):** Cấu hình chuẩn xác Callback URL và thêm email vào danh sách Test Users trên màn hình OAuth Consent.
* **Xử lý giới hạn ngôn ngữ của API:** Sửa đổi quy trình truyền tham số, đảm bảo luồng dữ liệu truyền vào Stability AI luôn là Tiếng Anh để tránh lỗi *“English is the only supported language”*.
* **Xử lý luồng Binary Data:** Phân biệt rõ sự kiện gửi `text` (chữ trơn) và `message` chứa ảnh, đảm bảo HTTP Request nhận được đúng file `data` để không bị lỗi rỗng (null file).

---
*Dự án được xây dựng và hoàn thiện bởi Nguyễn Văn Hoài.*