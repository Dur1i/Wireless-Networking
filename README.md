# 📡 Mạng Không Dây - Giám sát và Quản lý Wi-Fi qua Telegram Bot

## 📖 Giới thiệu tổng quan
Dự án này là đồ án môn học **Mạng Không Dây (Wireless Networking)**, nhằm giải quyết bài toán giám sát, quản lý và bảo mật thiết bị kết nối vào mạng Wi-Fi (WLAN) trong môi trường doanh nghiệp hoặc tổ chức.

Thay vì sử dụng chung một mật khẩu Wi-Fi (WPA2-Personal) dễ bị lộ và khó quản lý, hệ thống triển khai chuẩn xác thực bảo mật **WPA2-Enterprise** kết hợp cùng **RADIUS Server**. Đặc biệt, dự án tích hợp một **Telegram Bot** để quản trị viên có thể giám sát trạng thái kết nối theo thời gian thực (Real-time) và thực thi các lệnh chặn/mở thiết bị trực tiếp trên điện thoại.

**Thành viên thực hiện:**
- Ngô Quốc Cường
- Lương Hoàng Thông
- Trần Phan Cảnh Phúc

## 🎯 Mục tiêu dự án
1. **Triển khai WPA2-Enterprise:** Mỗi người dùng sử dụng tên đăng nhập và mật khẩu riêng biệt (chuẩn 802.1X / EAP-PEAP) để kết nối Wi-Fi.
2. **Kiến tạo hệ thống mạng cấp quyền:** Xây dựng máy chủ DHCP/DNS, quản lý phân giải tên miền và định tuyến qua Iptables/NAT.
3. **Phát triển Telegram Bot:** Giám sát thiết bị truy cập, gửi cảnh báo tức thời khi có người lạ kết nối và cung cấp giao diện dòng lệnh (Chatbot) để quản trị viên phản ứng nhanh chóng.

## 🛠️ Công nghệ & Giao thức sử dụng
Dự án được xây dựng toàn bộ trên môi trường Linux (Ubuntu 22.04 LTS) bằng cách tích hợp các giải pháp mã nguồn mở:
- **hostapd:** Phần mềm cấu hình Access Point ảo trên Linux để phát sóng Wi-Fi.
- **FreeRADIUS:** Máy chủ xác thực (Authentication), phân quyền (Authorization) và ghi nhận (Accounting) RADIUS (AAA).
- **AdGuard Home:** Đảm nhận vai trò cấp phát IP (DHCP Server), phân giải tên miền (DNS Server) và chặn quảng cáo/tên miền độc hại (DNS Filtering).
- **Iptables & IP Forwarding:** Cấu hình NAT (Masquerade) cho phép các thiết bị Wi-Fi truy cập Internet an toàn.
- **Python (python-telegram-bot):** Ngôn ngữ lập trình xây dựng logic cho Bot, kết nối API của AdGuard Home và đọc log hệ thống.

## 🚀 Các tính năng chính của Telegram Bot
Bot hỗ trợ hàng loạt lệnh (commands) quản trị mạng không dây trực tiếp từ khung chat:
- `/clients`: Hiển thị danh sách thiết bị đang online (bao gồm IP, MAC, Tên thiết bị).
- `/stats`: Thống kê tổng quan trạng thái hệ thống, truy vấn DNS, lưu lượng truy cập.
- `/topdomain`: Liệt kê top 10 tên miền được người dùng truy cập nhiều nhất.
- `/block <MAC>`: Lập tức ngắt kết nối và cho địa chỉ MAC này vào Blacklist.
- `/unblock <MAC>`: Gỡ địa chỉ MAC khỏi Blacklist, cho phép kết nối lại mạng.
- `/whitelist`: Quản lý danh sách các thiết bị tin cậy.

**Tính năng Cảnh báo Chủ động (Proactive Notification):** 
Bot sẽ tự động gửi một thông báo (kèm chuông báo) về ứng dụng Telegram của Quản trị viên ngay khi phát hiện có một địa chỉ MAC lạ xác thực thành công và nhận IP từ hệ thống mạng Wi-Fi.

## 📈 Kết quả đạt được
- Mô hình mạng Wi-Fi doanh nghiệp đã hoạt động thực tế trên máy tính đóng vai trò "All-in-One Gateway".
- Cải thiện đáng kể độ bảo mật của mạng không dây bằng cách dùng EAP-PEAP mã hóa phiên làm việc.
- Đổi mới phương thức quản trị mạng truyền thống (giao diện Web hoặc CLI phức tạp) sang hình thức **ChatOps**, giúp giảm thời gian xử lý sự cố (Incident Response) xuống dưới 30 giây.

***

*Quản lý thiết bị BYOD (Bring Your Own Device) giờ đây trở nên dễ dàng và an toàn hơn bao giờ hết nhờ sự hỗ trợ của Telegram Bot!*
