# Nhật ký Học tập & Xử lý Sự cố (Learning & Troubleshooting Log)

Ghi chép ngắn gọn mỗi tuần giúp bạn bám nhịp **10–15 giờ/tuần**, đồng thời tích lũy kho câu chuyện thực tế (**"hệ thống từng lỗi gì, mình đã debug thế nào"**) để trả lời phỏng vấn rất thuyết phục.

---

## 1. Nhật ký Tiến độ Hàng tuần (Weekly Study Log)

> Thêm 1 dòng mới vào cuối bảng sau mỗi tuần học. Dòng đầu tiên là ví dụ minh họa cách ghi.

| Tuần | Giai đoạn | Giờ học | Hoàn thành chính | Kiến thức / Bài học rút ra | Mục tiêu tuần tới |
| :--- | :---: | :---: | :--- | :--- | :--- |
| *[Ví dụ] Tuần 01* | *GĐ 1* | *12h* | *Hoàn thành Lab 01 backup + systemd timer* | *Phân biệt được `systemd timer` và `cron`, biết lọc lỗi theo service với `journalctl -u`* | *Làm Lab 02 debug mạng & `ss`/`curl`* |
| | | | | | |

---

## 2. Nhật ký Sự cố & Debug (Troubleshooting Log)

> Mỗi lần gặp bug khó (lỗi Docker network, Nginx 502, IAM permission denied, Terraform state lock, K8s CrashLoopBackOff, RAG retrieval sai...), hãy ghi lại 5 dòng theo mẫu dưới đây.

### [Ví dụ mẫu] Không kết nối được FastAPI trong Docker từ trình duyệt / Nginx
- **Ngày & Giai đoạn**: `YYYY-MM-DD` · Giai đoạn 1/2
- **Môi trường**: Ubuntu VPS / Docker Compose
- **Triệu chứng**: Gọi `curl localhost:8000/health` từ ngoài container báo `Connection refused` hoặc Nginx trả về `502 Bad Gateway` dù container vẫn ở trạng thái `Up`.
- **Nguyên nhân gốc**: Uvicorn bên trong container bind vào `127.0.0.1` (chỉ lắng nghe loopback nội bộ container) thay vì `0.0.0.0`.
- **Cách chẩn đoán & khắc phục**: Kiểm tra port đang lắng nghe trong container bằng `ss -tlnp` / xem log service; sửa lệnh khởi chạy thành `--host 0.0.0.0` và kiểm tra lại healthcheck.
- **Biện pháp phòng ngừa**: Luôn kiểm chứng binding address và cấu hình `HEALTHCHECK` thực tế gọi endpoint `/health` trong Dockerfile/Compose.

---

<!-- Dán mẫu dưới đây cho mỗi sự cố mới -->

### [Tiêu đề sự cố ngắn gọn]
- **Ngày & Giai đoạn**: `YYYY-MM-DD` · Giai đoạn X
- **Môi trường**: WSL2 / Ubuntu VPS / AWS / Kubernetes
- **Triệu chứng**: 
- **Nguyên nhân gốc**: 
- **Cách chẩn đoán & khắc phục**: 
- **Biện pháp phòng ngừa**: 

---

### SSH từ Ubuntu WSL2 vào VPS báo `Permission denied (publickey)` dù Windows vẫn kết nối được
- **Ngày & Giai đoạn**: `2026-12-08` · Ngày 0 (Chuẩn bị môi trường)
- **Môi trường**: WSL2 (Ubuntu 24.04) / Ubuntu VPS
- **Triệu chứng**: Chạy `ssh -p <SSH_PORT> <USER>@<VPS_IP>` (hoặc `ssh vps-lab`) từ Ubuntu WSL2 bị từ chối với lỗi `Permission denied (publickey)`, trong khi SSH từ Windows vẫn đăng nhập bình thường.
- **Nguyên nhân gốc**: Windows (`C:\Users\<WIN_USER>\.ssh`) và Ubuntu WSL2 (`~/.ssh`) dùng hai thư mục cấu hình và hai cặp khóa `ed25519` độc lập. File `~/.ssh/authorized_keys` trên VPS mới chỉ chứa public key của Windows, chưa có public key của WSL2.
- **Cách chẩn đoán & khắc phục**: Đối chiếu danh sách key giữa Windows và WSL2 để xác nhận khác cặp khóa; lấy nội dung `~/.ssh/id_ed25519.pub` trong WSL2, SSH vào VPS từ Windows rồi nối thêm (`>>`) vào `~/.ssh/authorized_keys` (giữ quyền `~/.ssh` là `700`, `authorized_keys` là `600`) trong khi vẫn giữ phiên SSH cũ mở; sau đó cấu hình alias `vps-lab` trong `~/.ssh/config` (quyền `600`) kèm `IdentityFile` và `IdentitiesOnly yes` rồi kiểm tra lại bằng `ssh vps-lab`.
- **Biện pháp phòng ngừa**: Giữ mỗi môi trường/thiết bị một cặp SSH key riêng (không copy private key hay symlink `~/.ssh` từ ổ NTFS Windows để tránh lỗi quyền `600`); luôn dùng `>>` khi thêm key vào `authorized_keys`, giữ phiên SSH đang sống khi test, và luôn bật `IdentitiesOnly yes` trong `~/.ssh/config`.
