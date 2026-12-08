# Linux Ops Lab (Giai đoạn 1)

> **Tài liệu liên quan**: [ROADMAP.md](../../ROADMAP.md) · [phases/phase-01.md](../../phases/phase-01.md)

## 1. Mục tiêu của `linux-ops-lab`

Rèn luyện năng lực vận hành và chẩn đoán sự cố Ubuntu Server ở mức thực chiến — bao gồm Linux internals, `systemd`, `journalctl`, networking (`ss`, `curl`, `dig`, `tcpdump`), Bash scripting chuẩn production, Git workflow và bảo mật hệ thống — làm nền tảng trước khi triển khai dự án flagship `OpsDesk AI`.

## 2. Danh sách 3 Mini-Labs

| Thư mục | Tên bài lab | Trọng tâm thực hành |
| :--- | :--- | :--- |
| `lab-01-health-backup/` | **Server Health & Backup Automation** | Bash strict mode (`set -euo pipefail`), kiểm tra `shellcheck`, thu thập chỉ số hệ thống, nén/xoay vòng backup và chạy định kỳ bằng `systemd timer`. |
| `lab-02-systemd-network/` | **Systemd Service & Network Troubleshooting** | Đóng gói Python HTTP API tối giản chạy qua `systemd` (`127.0.0.1:18080`) và lập Runbook debug 4 kịch bản lỗi mạng/dịch vụ. |
| `lab-03-hardening/` | **Ubuntu VPS Security Hardening** | Read-only Security Audit trên `vps-ops`, thực hành hardening `sshd_config`/`UFW`/`fail2ban` trong sandbox WSL2 + tùy chọn Bonus Cloudflare Tunnel. |

## 3. Quy tắc An toàn Môi trường

- **Mô hình Hybrid cô lập (Zero Blast Radius)**: Vì `vps-ops` đang chạy chung dịch vụ của các user khác, Lab 01–02 chỉ chạy cô lập trong `/home/ops/ops-lab/`, dùng unit tiền tố `ops-lab-*` (`User=ops`) và chỉ bind nội bộ `127.0.0.1:18080`. Lab 03 trên `vps-ops` chỉ thực hiện **read-only audit**; mọi thao tác chỉnh sửa `sshd_config`, `UFW`, `fail2ban` và bài kiểm tra Break-Fix Drill chạy hoàn toàn trên sandbox cô lập tại WSL2.
- **Bảo mật thông tin khi đẩy lên Git**: Tuyệt đối không ghi địa chỉ IP thật, `<SSH_PORT>` thật, tên user dịch vụ khác hoặc API keys/private keys vào repo; chỉ dùng alias `vps-ops` và placeholder.
