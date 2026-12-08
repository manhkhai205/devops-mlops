# Checklist Chuẩn bị Môi trường (Ngày 0 & Just-in-Time)

Tài liệu này giúp bạn chuẩn bị đúng những thứ cần thiết ngay từ **Ngày 0** để bắt đầu Giai đoạn 1 trơn tru mà **không cài thừa công cụ** của các tháng sau.

---

## 1. Cần chuẩn bị ngay trước Giai đoạn 1 (Ngày 0 — Bắt buộc)

### A. Máy cá nhân (Windows + WSL2)

- [x] Bật **WSL2** và cài **Ubuntu 24.04 LTS** từ Microsoft Store / `wsl --install`.

- [x] Cài **VS Code** trên Windows kèm extension **WSL** và **Remote - SSH**.

- [x] Cấu hình **Git** trong WSL2 (`user.name`, `user.email`, `init.defaultBranch = main`) và tạo **SSH key (**`ed25519`**)** thêm vào tài khoản GitHub (kèm bật **2FA** cho GitHub).

- [x] Cài **Docker** (Docker Desktop bật tích hợp WSL2, hoặc Docker Engine trực tiếp trong WSL2).

- [x] Cài **Python** và trình quản lý gói hiện đại `uv` trong WSL2 để dùng xuyên suốt cho scripting và Python/ML.

### B. Môi trường Lab chạy 24/7 (Ubuntu VPS)

- [x] Chuẩn bị quyền truy cập **Ubuntu Server VPS** (`vps-ops`, user `ops` có `sudo`) — *Lưu ý thực tế: VPS hiện đang chạy chung dịch vụ của user khác, vì vậy áp dụng mô hình **Hybrid an toàn (Zero Blast Radius)**: chỉ thao tác cô lập dưới user `ops` cho Lab 01–02; mọi thao tác sửa `sshd_config`/`UFW`/`fail2ban` và Break-Fix Drill thực hành trên sandbox cô lập tại WSL2.*

- [x] Kiểm tra đăng nhập thành công từ WSL2 vào VPS qua SSH (`ssh vps-ops`).

### C. Tài khoản Cloud & Edge (Bảo vệ chi phí từ Ngày 0)

- [ ] Tạo / kiểm tra tài khoản **AWS** *(Tạm hoãn — bắt buộc hoàn tất trước khi bắt đầu Giai đoạn 3)*:
    - [ ] Bật **MFA cho Root User**, không dùng Root User để thực hành hàng ngày.

    - [ ] Tạo **IAM User / IAM Identity Center** có quyền quản trị để làm việc hàng ngày và bật MFA.

    - [ ] Thiết lập **AWS Budgets** gửi email cảnh báo chi phí tại các mốc **1 USD**, **5 USD**, và **10 USD**/tháng.

- [x] Tạo tài khoản **Cloudflare Free Tier** (chuẩn bị sẵn cho Giai đoạn 1–2; nếu có một domain cá nhân giá rẻ sẽ rất tiện cho lab HTTPS và Tunnel) (domain: greensm-futurecare.cloud).

---

## 2. Công cụ Cài đặt theo Giai đoạn (Just-in-Time — Chưa cần cài ở Ngày 0)

| Giai đoạn         | Công cụ cài bổ sung khi bắt đầu giai đoạn                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Giai đoạn 1**   | `shellcheck` (lint Bash), `jq` (xử lý JSON), tùy chọn `keychain` (giữ `ssh-agent` cho key có passphrase), `cloudflared` *(tùy chọn Bonus Lab 03, bắt buộc ở GĐ 2)*.            |
| **Giai đoạn 2**   | `make` (`Makefile`), `Trivy` (scan image), `cloudflared` (Cloudflare Tunnel — bắt buộc từ GĐ 2), tạo repo riêng `opsdesk-ai` trên GitHub.                                       |
| **Giai đoạn 3**   | `AWS CLI v2`, `Terraform`, `tflint`.                                                                                                                                            |
| **Giai đoạn 4**   | `kubectl`, `helm`, `kind` (local) hoặc `k3s` (VPS), `locust` (hoặc `k6`), `gitleaks`.                                                                                           |
| **Giai đoạn 5**   | `dvc`, `mlflow`, `prefect`, `evidently`, `datasets` (cài trong môi trường Python bằng `uv`).                                                                                    |
| **Giai đoạn 6–7** | `ollama` (Docker), `huggingface-cli` (`HF_TOKEN`), `litellm`, `langfuse`, `ragas` / `deepeval`; tạo API keys free/cheap tier (`Gemini`, `OpenRouter`) và thiết lập spend limit. |

---

## 3. Bài kiểm tra nhanh trước khi sang Giai đoạn 1

Đảm bảo các kiểm tra dưới đây đều thông suốt:

1. Mở được terminal **Ubuntu WSL2** và chạy thành công `git --version`.
2. Chạy thành công `docker run --rm hello-world` trong WSL2.
3. Chạy `ssh -T git@github.com` nhận phản hồi xác thực thành công từ GitHub.
4. SSH vào được **Ubuntu VPS** (`ssh vps-ops`) từ WSL2 và xác nhận phạm vi cô lập (không làm ảnh hưởng user/dịch vụ khác).
5. *(Tạm hoãn sang trước Giai đoạn 3)* Xác nhận **AWS Budgets** đã kích hoạt cảnh báo email ở mốc **1 USD**.
6. *(Khuyến nghị trước Phiên 1.1)* Cài `shellcheck` và `jq` trên WSL2, đồng thời tạo commit đầu tiên và gắn remote GitHub cho repo `devops-mlops`.
