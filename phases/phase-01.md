# Giai đoạn 1 — Kế hoạch Chi tiết: Linux Production, Networking & Automation

> **Tài liệu liên quan**: [ROADMAP.md](../ROADMAP.md) · [PROJECTS.md](../PROJECTS.md) · [SETUP.md](../SETUP.md) · [LEARNING_LOG.md](../LEARNING_LOG.md)

---

## 1. Tổng quan & Mục tiêu Giai đoạn 1

- **Thời lượng**: **3 tuần** (Tuần 1–3) · **10–15 giờ/tuần**.
- **Nhịp độ đề xuất**: **5 phiên/tuần**, mỗi phiên **2.5–3 giờ** theo nguyên tắc **30% Đọc Docs & Lý thuyết / 70% Thực hành**.
- **Mục tiêu cốt lõi**: Vượt qua mức "dùng được lệnh cơ bản" để tự tin chẩn đoán sự cố tiến trình, ổ đĩa, dịch vụ `systemd`, kết nối mạng (`ss`, `curl`, `dig`, `tcpdump`), tự động hóa tác vụ bằng `Bash`, chuẩn hóa quy trình `Git/GitHub`, và nắm nguyên lý hardening Ubuntu Server.
- **Sản phẩm đầu ra**: 3 Mini-Labs tự tay xây dựng trong `labs/linux-ops-lab/` (gửi qua 3 Pull Requests chuẩn Conventional Commits).
- **Exit Criteria (Điều kiện tốt nghiệp Giai đoạn 1)**: Hoàn thành bài diễn tập **Break-Fix Drill (< 15 phút)** trên sandbox cô lập — chẩn đoán đúng nguyên nhân gốc (root cause) và khôi phục hệ thống khi bị lỗi dịch vụ, lỗi mạng/port và đầy ổ đĩa hoặc cạn inode.

---

## 2. Nguyên tắc An toàn Môi trường (Hybrid — Zero Blast Radius)

Vì `vps-ops` (user `ops`, có quyền `sudo`) hiện đang **chạy chung dịch vụ của các user khác**, mọi bài thực hành phải tuân thủ ranh giới cô lập tuyệt đối dưới đây để không gây gián đoạn cho môi trường dùng chung:

| Môi trường | Phạm vi sử dụng trong Giai đoạn 1 | Quy tắc an toàn bắt buộc |
| :--- | :--- | :--- |
| **WSL2 (Ubuntu 24.04)** | Viết code, chạy `shellcheck`, thực hành Git/GitHub, đọc docs, test script cục bộ | Không lưu secrets hay cấu hình nhạy cảm lên Git |
| **Ubuntu VPS (`vps-ops`)** | Chạy **Lab 01** & **Lab 02** cô lập hoàn toàn dưới user `ops`; chạy **Security Audit chỉ đọc (read-only)** ở Lab 03 | Chỉ thao tác trong `/home/ops/ops-lab/`; unit `systemd` đặt tiền tố `ops-lab-*` (`User=ops`); API chỉ bind `127.0.0.1:18080`; **TUYỆT ĐỐI KHÔNG** sửa `/etc/ssh/sshd_config`, không `ufw reset`/`disable`, không bật `fail2ban` trên VPS dùng chung |
| **Sandbox cô lập tại WSL2** *(Docker Ubuntu hoặc VM local)* | Thực hành sửa `sshd_config`, `UFW`, `fail2ban`, mô phỏng lỗi mạng/port, mô phỏng đầy ổ đĩa (loopback) và **Break-Fix Drill < 15 phút** | Thoải mái phá và sửa lại từ đầu; hỏng thì dựng lại container/VM mới trong vài giây |

> [!CAUTION]
> **Bảo mật thông tin khi push GitHub**: Tuyệt đối không ghi địa chỉ IP thật của `vps-ops`, số `<SSH_PORT>` thật, tên user của dịch vụ khác hoặc token/key thật vào bất kỳ tài liệu, script hay commit nào trong repo. Chỉ dùng alias `vps-ops` và placeholder `<SSH_PORT>`.

---

## 3. Chuẩn bị 30 phút trước Phiên 1.1

Hoàn thành nhanh các đầu việc nhỏ còn lại từ kiểm tra [SETUP.md](../SETUP.md):

1. **Cài công cụ bổ trợ trên WSL2**: cài `shellcheck` (lint Bash) và `jq` (xử lý JSON); tùy chọn cài `keychain` nếu muốn giữ `ssh-agent` qua các phiên terminal cho khóa `~/.ssh/id_ed25519` có passphrase.
2. **Đẩy Learning Hub Repo lên GitHub**:
   - Tạo repository mới tên `devops-mlops` trên tài khoản GitHub của bạn (chưa tạo sẵn README/gitignore trên web để tránh lệch lịch sử).
   - Tại máy WSL2, rà soát `git status`, tạo commit đầu tiên trên nhánh `main` theo chuẩn Conventional Commits (`chore: initialize learning hub docs`), gắn `remote origin` qua SSH (`git@github.com:...`) và push lên `main`.

---

## 4. Quy ước Git Workflow & Cấu trúc `labs/linux-ops-lab/`

Mỗi Mini-Lab được phát triển trên **1 nhánh riêng**, tự mở **Pull Request** trên GitHub để kiểm tra diff trước khi merge vào `main` (chưa tạo sẵn thư mục `labs/` trước để bạn tự dựng qua từng nhánh):

```text
labs/
└── linux-ops-lab/
    ├── README.md                          # Tổng quan 3 labs, môi trường & quy ước an toàn
    ├── lab-01-health-backup/              # Nhánh: feat/lab-01-health-backup
    │   ├── README.md                      # Kiến trúc, hướng dẫn chạy & bằng chứng kiểm chứng
    │   └── ...                            # Bash script health/backup + systemd timer/service specs
    ├── lab-02-systemd-network/            # Nhánh: feat/lab-02-systemd-network
    │   ├── README.md                      # Cách chạy API, kết quả curl/ss/dig & runbook 4 lỗi
    │   └── ...                            # Minimal Python API + ops-lab-api.service unit
    └── lab-03-hardening/                  # Nhánh: feat/lab-03-hardening
        ├── README.md                      # Hardening checklist + quy trình khôi phục khóa SSH
        ├── vps-audit-report.md            # Báo cáo read-only audit trên vps-ops (đã che IP/port)
        └── ...                            # Config mẫu trên sandbox & ghi chú Bonus Tunnel (nếu làm)
```

- **Quy ước commit**: Dùng Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
- **Self-Review Checklist trước khi merge mỗi PR**:
  1. Không lộ IP thật, `<SSH_PORT>` thật, username nhạy cảm hoặc `.env`/keys.
  2. Mọi file `.sh` vượt qua `shellcheck` không còn lỗi/cảnh báo nghiêm trọng.
  3. Mỗi thư mục Lab đều có `README.md` mô tả rõ cách chạy, lệnh kiểm chứng và kết quả thực tế.

---

## 5. Lộ trình Chi tiết 3 Tuần (15 Phiên học)

```mermaid
flowchart LR
    P0["Chuẩn bị (30p): shellcheck, jq, GitHub remote"] --> W1["Tuần 1: Linux Internals, Bash & Lab 01"]
    W1 --> W2["Tuần 2: Networking, systemd & Lab 02"]
    W2 --> W3["Tuần 3: Audit, Hardening Sandbox, Tunnel Bonus & Drill 15p"]
```

---

### Tuần 1 — Linux Internals, Bash Bài bản & Git Workflow (`Lab 01`)

> **Mục tiêu tuần**: Làm chủ kiến thức tiến trình, ổ đĩa/inode, quyền Linux; viết được Bash script an toàn theo chuẩn production; vận hành định kỳ bằng `systemd timer` và thành thạo Git branch/rebase/conflict.

#### Phiên 1.1 — Git Workflow chuẩn Team & Bài tập Merge/Rebase Conflict (~2.5 giờ)
- **Môi trường**: WSL2 + GitHub.
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc mục Branching, Rebasing và Resolving Conflicts trong *Pro Git Book*.
  - Nắm sự khác biệt giữa `git merge` (giữ lịch sử rẽ nhánh) và `git rebase` (tuyến tính lịch sử), khi nào **không** được rebase nhánh đã chia sẻ (`main`).
  - Hiểu cấu trúc Conventional Commits (`feat`, `fix`, `docs`, `chore`).
- **Thực hành (70%)**:
  1. Tạo nhánh `feat/lab-01-health-backup` từ `main`, khởi tạo `labs/linux-ops-lab/README.md` và commit đầu tiên.
  2. **Conflict Drill (trên 2 nhánh nháp cục bộ `drill/a` và `drill/b`, xong việc xóa nhánh nháp)**: cố tình sửa cùng một dòng trong một file nháp trên cả hai nhánh, thực hành giải quyết conflict **lần 1 bằng `git merge`** và **lần 2 bằng `git rebase`**, quan sát lịch sử bằng `git log --oneline --graph --all`.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Repo `devops-mlops` đã có trên GitHub; hiểu và tái hiện được conflict + cách xử lý sạch sẽ.
  - *Câu hỏi 1*: Vì sao `git rebase` một nhánh đã push và có người khác đang kéo về lại nguy hiểm?
  - *Câu hỏi 2*: Trong file conflict, phần giữa `<<<<<<<` và `=======` đại diện cho nhánh nào khi bạn chạy `git merge` so với khi bạn chạy `git rebase`?

#### Phiên 1.2 — Tiến trình, Bộ nhớ, Disk/Inode & Phân quyền trên Ubuntu Server (~2.5–3 giờ)
- **Môi trường**: `vps-ops` (chỉ đọc/kiểm tra) + WSL2.
- **Đọc Docs & Lý thuyết (30%)**:
  - Tìm hiểu vòng đời tiến trình Linux (PID, PPID, signal `SIGTERM` vs `SIGKILL`, zombie process), bộ nhớ (`free -h`, cache/buffer vs available), và cách hệ thống tệp quản lý dung lượng (`block` vs `inode`).
  - Ôn cơ chế phân quyền `rwx` cho file/directory, `chmod` số bát phân (`750`, `640`, `600`), `chown`, và cách kiểm tra quyền `sudo` (`sudo -l`).
- **Thực hành (70%)**:
  1. Trên `vps-ops`, chạy kiểm tra tổng quan bằng `ps aux`, `top`/`htop`, `free -h`, `df -h`, `df -i`, `du -sh` (trong phạm vi `/home/ops` và thư mục đọc được), `lsof` (kiểm tra file đang bị process giữ).
  2. Ghi chú giải thích sự khác biệt giữa kịch bản **hết dung lượng block (`df -h` 100%)** và **hết inode (`df -i` 100%)**, kèm tình huống một file đã `rm` nhưng `df -h` vẫn chưa giảm dung lượng vì process vẫn đang mở file descriptor.
  3. Tạo không gian làm việc cô lập `/home/ops/ops-lab/` trên `vps-ops` với quyền thư mục chặt chẽ.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Ghi tóm tắt lệnh chẩn đoán hệ thống vào ghi chú học tập; tạo sẵn `/home/ops/ops-lab/`.
  - *Câu hỏi 1*: Nếu `df -h` báo ổ đĩa mới dùng 40% nhưng hệ thống vẫn báo `No space left on device` khi tạo file mới, bạn kiểm tra gì đầu tiên?
  - *Câu hỏi 2*: Khi bạn xóa một file log 10 GB đang được một service mở ghi liên tục, tại sao `df -h` chưa giải phóng dung lượng ngay?

#### Phiên 1.3 — Bash Scripting chuẩn Production cho Lab 01 (~3 giờ)
- **Môi trường**: WSL2 (`shellcheck`) → copy/test thử trên `vps-ops` (`/home/ops/ops-lab/`).
- **Đọc Docs & Lý thuyết (30%)**:
  - Tìm hiểu ý nghĩa từng cờ trong `set -euo pipefail`, `IFS`, exit codes (`0` vs khác `0`), `trap ... EXIT/ERR` để dọn file tạm khi script lỗi giữa chừng.
  - Đọc các cảnh báo phổ biến của `shellcheck` (quote biến tránh word splitting, tránh parse `ls`, dùng `mktemp` an toàn).
- **Thực hành (70%)**:
  - Tự thiết kế và viết script cho **Lab 01 — Server Health & Backup Automation** theo đặc tả kỹ thuật sau *(không dùng script mẫu có sẵn)*:
    1. Bật strict mode (`set -euo pipefail`), phân tách rõ biến cấu hình (đầu script hoặc file config riêng), hàm thu thập chỉ số, hàm backup và hàm dọn dẹp (`trap`).
    2. **Thu thập Health Metrics**: thời gian UTC/local, uptime/load average, % sử dụng RAM, % dung lượng Disk & Inode của `/`, trạng thái active/failed của các service `systemd` được liệt kê trong danh sách kiểm tra; xuất log theo định dạng rõ ràng (text có cấu trúc hoặc JSON hợp lệ kiểm tra được bằng `jq`).
    3. **Backup & Rotation**: nén `.tar.gz` một thư mục cấu hình thử nghiệm bên trong `/home/ops/ops-lab/sample-configs/` vào thư mục backup có gắn timestamp; kiểm tra tính toàn vẹn file nén sau khi tạo; tự động xoay vòng xóa các bản backup cũ hơn N ngày (hoặc chỉ giữ lại K bản mới nhất).
    4. Chạy `shellcheck` cho tới khi sạch lỗi/cảnh báo; test cả happy path lẫn trường hợp thư mục nguồn không tồn tại để kiểm chứng exit code và `trap`.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Script chạy pass `shellcheck` và thực thi thành công trên WSL2 lẫn `/home/ops/ops-lab/`.
  - *Câu hỏi 1*: `set -e` đôi khi không dừng script trong trường hợp nào (ví dụ trong `if`, pipeline hoặc lệnh nối `||`), và `set -o pipefail` giải quyết vấn đề gì?
  - *Câu hỏi 2*: Tại sao luôn phải đặt dấu ngoặc kép quanh biến chuỗi trong Bash (ví dụ biến đường dẫn file)?

#### Phiên 1.4 — `systemd` Timers vs `cron` & Lọc Log với `journalctl` (~2.5–3 giờ)
- **Môi trường**: `vps-ops` (cô lập dưới user `ops`).
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc manpage/docs của `systemd.service`, `systemd.timer`, và `journalctl`.
  - So sánh `cron` truyền thống với `systemd timer` (quản lý log tập trung qua `journald`, cơ chế `OnCalendar`, `Persistent=true`, `RandomizedDelaySec`, giới hạn tài nguyên, chạy phụ thuộc điều kiện).
- **Thực hành (70%)**:
  1. Thiết kế cặp unit `ops-lab-health-backup.service` (`Type=oneshot`, `User=ops`) và `ops-lab-health-backup.timer` (cấu hình chạy định kỳ thử nghiệm, bật `Persistent=true`).
  2. Triển khai cô lập trên `vps-ops`: xác thực cú pháp unit bằng `systemd-analyze verify`, nạp daemon, kích hoạt timer, dùng `systemctl list-timers` để kiểm tra lịch chạy tiếp theo, và kích hoạt chạy thủ công 1 lần để kiểm tra log.
  3. Thực hành lọc log bằng `journalctl`: lọc theo unit (`-u`), theo khoảng thời gian (`--since "10 minutes ago"`), theo mức ưu tiên (`-p err`), xem ở định dạng JSON (`-o json-pretty`) hoặc theo dõi real-time (`-f`).
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Timer chạy thành công theo lịch trên `vps-ops` trong phạm vi user `ops`; đọc được log chạy chuẩn qua `journalctl`.
  - *Câu hỏi 1*: `Persistent=true` trong `systemd.timer` có tác dụng gì nếu server bị tắt đúng thời điểm lịch chạy?
  - *Câu hỏi 2*: Tại sao `Type=oneshot` thường được dùng cho job backup chạy định kỳ thay vì `Type=simple`?

#### Phiên 1.5 — Đóng gói Lab 01, Pull Request & Ghi Nhật ký Tuần 1 (~2 giờ)
- **Môi trường**: WSL2 + GitHub.
- **Đọc Docs & Lý thuyết (30%)**:
  - Rà soát cách viết tài liệu kỹ thuật ngắn gọn cho repo vận hành (Mục tiêu, Kiến trúc/Luồng chạy, Hướng dẫn cài đặt & kiểm chứng, Đầu ra mẫu đã che thông tin nhạy cảm).
- **Thực hành (70%)**:
  1. Hoàn thiện `labs/linux-ops-lab/README.md` và `labs/linux-ops-lab/lab-01-health-backup/README.md` kèm script và file unit mẫu (không chứa IP thật/tên user ngoài phạm vi lab).
  2. Chạy kiểm chứng cuối cùng toàn bộ checklist của Lab 01.
  3. Push nhánh `feat/lab-01-health-backup`, mở Pull Request trên GitHub, tự review theo checklist ở Mục 4 rồi merge vào `main`.
  4. Cập nhật 1 dòng vào bảng **Weekly Study Log** trong [LEARNING_LOG.md](../LEARNING_LOG.md).
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: PR Lab 01 đã merge vào `main`; `LEARNING_LOG.md` đã ghi Tuần 01.
  - *Câu hỏi 1*: Nếu script backup chạy qua `systemd` bị lỗi ghi file dù chạy tay bằng user `ops` vẫn được, những nguyên nhân nào có thể xảy ra?
  - *Câu hỏi 2*: Bạn sẽ chứng minh thế nào với người review rằng việc xoay vòng backup không xóa nhầm toàn bộ bản sao lưu khi thư mục đích rỗng?

---

### Tuần 2 — Systemd Services & Networking Thực chiến (`Lab 02`)

> **Mục tiêu tuần**: Nắm vững luồng kết nối TCP/IP, DNS, HTTP/TLS; triển khai được một Python API chạy ổn định dưới quyền user riêng qua `systemd`; hình thành quy trình debug mạng/service có hệ thống từ dưới lên trên.

#### Phiên 2.1 — TCP/IP, Sockets/Ports & DNS Resolution (~2.5–3 giờ)
- **Môi trường**: WSL2 + `vps-ops` (read-only network inspect).
- **Đọc Docs & Lý thuyết (30%)**:
  - Ôn mô hình TCP/IP (tầng Link → Network/IP → Transport TCP/UDP → Application), quá trình TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`) và ý nghĩa trạng thái socket (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`).
  - Phân biệt rõ địa chỉ bind `127.0.0.1` (loopback, chỉ nội bộ máy đó gọi được) vs `0.0.0.0` (mọi network interface).
  - Hiểu thứ tự phân giải tên miền trên Ubuntu (`/etc/hosts` → `systemd-resolved` / `/etc/resolv.conf` → DNS Server) và các bản ghi phổ biến (`A`, `AAAA`, `CNAME`, `TXT`).
- **Thực hành (70%)**:
  1. Sử dụng `ip addr`, `ip route`, `ss -tlnp`, `ss -tan` để đọc bảng định tuyến và kiểm tra socket đang lắng nghe trên cả WSL2 và `vps-ops`.
  2. Thực hành `dig` (`+short`, `+trace`, chỉ định DNS resolver cụ thể như `@1.1.1.1`) đối chiếu bản ghi DNS của một domain công khai (ví dụ `greensm-futurecare.cloud` hoặc domain tài liệu chuẩn) để hiểu TTL và chuỗi ủy quyền DNS.
  3. Vẽ/ghi lại sơ đồ tư duy các bước kiểm tra khi không gọi được một endpoint qua tên miền (từ DNS → Route → Port Listen → Firewall → Application).
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Nắm chắc cờ lệnh `ss` và `dig`, hoàn thành checklist khoanh vùng lỗi mạng 5 lớp.
  - *Câu hỏi 1*: Sự khác nhau thực tế về khả năng truy cập từ bên ngoài khi một dịch vụ hiển thị `127.0.0.1:18080` so với `0.0.0.0:18080` trong `ss -tlnp` là gì?
  - *Câu hỏi 2*: Khi `curl https://example.com` báo lỗi không phân giải được tên miền, lệnh nào giúp phân biệt lỗi do `/etc/resolv.conf` trên máy hay lỗi bản ghi DNS trên mạng?

#### Phiên 2.2 — HTTP/HTTPS, TLS Handshake & Bắt gói tin `tcpdump` (~2.5 giờ)
- **Môi trường**: WSL2.
- **Đọc Docs & Lý thuyết (30%)**:
  - Tìm hiểu luồng TLS handshake cơ bản (xác minh chứng chỉ X.509, SAN, chuỗi CA, SNI — Server Name Indication) và các nhóm HTTP status codes (`2xx`, `3xx`, `4xx`, `5xx`).
  - Hiểu cách đọc output của `curl -v` và `openssl s_client -connect ... -servername ...`.
  - Nắm cú pháp filter cơ bản của `tcpdump` theo interface (`-i lo`), port (`port 18080`), cờ `-nn`, `-c`.
- **Thực hành (70%)**:
  1. Dùng `curl -v -I` và `openssl s_client` kiểm tra TLS handshake, ngày hết hạn certificate và HTTP headers của một trang HTTPS chuẩn (và kiểm tra luôn `greensm-futurecare.cloud` nếu đã trỏ DNS).
  2. Chạy tạm một HTTP server local đơn giản trên WSL2 ở loopback, dùng `tcpdump -i lo -nn port ...` trong terminal thứ hai để quan sát trực tiếp 3-way handshake, gói HTTP request/response và đóng kết nối khi gọi `curl`.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Đọc hiểu được log `curl -v`, kiểm tra được hạn chứng chỉ TLS, bắt và đọc được TCP handshake trên loopback.
  - *Câu hỏi 1*: Tham số `-servername` (SNI) trong `openssl s_client` dùng để làm gì khi nhiều website dùng chung một địa chỉ IP?
  - *Câu hỏi 2*: Trong `tcpdump`, nếu bạn thấy client gửi gói `SYN` nhưng không nhận lại gói nào (hoặc nhận `RST`), hai trường hợp đó gợi ý nguyên nhân khác nhau thế nào?

#### Phiên 2.3 — Đưa Python API lên `systemd` chuẩn Production cho Lab 02 (~3 giờ)
- **Môi trường**: WSL2 → triển khai cô lập trên `vps-ops` (`/home/ops/ops-lab/`, port `127.0.0.1:18080`).
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc các directive quan trọng của `systemd.service` và `systemd.exec`: `WorkingDirectory`, `EnvironmentFile`, `ExecStart`, `Restart=on-failure`, `RestartSec`, `StartLimitIntervalSec` / `StartLimitBurst`, `StandardOutput=journal`, và chỉ thị hardening nhẹ (`NoNewPrivileges=true`, `PrivateTmp=true`).
- **Thực hành (70%)**:
  1. Tạo nhánh `feat/lab-02-systemd-network`.
  2. Tự viết một Python HTTP API tối giản (dùng `http.server` trong stdlib hoặc `uv` để không làm phình phụ thuộc hệ thống trên VPS) có tối thiểu 2 endpoints: `/health` (trả HTTP `200` + JSON trạng thái) và `/info` (trả hostname và thời gian uptime của process, đọc port từ biến môi trường).
  3. Triển khai trên `vps-ops` dưới dạng `ops-lab-api.service`:
     - Chạy dưới `User=ops`, mã nguồn đặt tại `/home/ops/ops-lab/api/`, biến môi trường đọc từ file riêng có quyền `600`.
     - Bind **chỉ** vào `127.0.0.1:18080` để không lộ port ra Internet.
     - Kiểm thử cơ chế tự hồi phục: thử `kill` PID của process Python để kiểm chứng `systemd` tự động khởi động lại sau `RestartSec`, đồng thời kiểm tra log trên `journalctl -u ops-lab-api`.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: `curl -s http://127.0.0.1:18080/health | jq .` trả `200` trên `vps-ops`; kill process và thấy `systemd` tự restart thành công.
  - *Câu hỏi 1*: Sự khác nhau giữa `Restart=always` và `Restart=on-failure` là gì, và tại sao `RestartSec` lại quan trọng khi ứng dụng bị lỗi cấu hình?
  - *Câu hỏi 2*: Tại sao không nên ghi trực tiếp secret hoặc biến cấu hình nhạy cảm ngay trong file `.service` mà nên tách sang `EnvironmentFile` với quyền `600`?

#### Phiên 2.4 — Thực hành 4 Kịch bản Debug Mạng & Dịch vụ Có chủ đích (~3 giờ)
- **Môi trường**: Sandbox local trên WSL2 (hoặc test cô lập ở một port phụ cục bộ để giữ sạch `vps-ops`).
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc lại phương pháp luận chẩn đoán sự cố theo tầng: **Tầng Dịch vụ (`systemctl`, `journalctl`) → Tầng Socket/Port (`ss`) → Tầng Mạng/DNS (`dig`, `ip`, `tcpdump`) → Tầng Ứng dụng (`curl -v`)**.
- **Thực hành (70%)**:
  - Tự tái hiện từng lỗi một trong môi trường sandbox/local, ghi lại triệu chứng ban đầu, lệnh chẩn đoán đã dùng và cách sửa cho **cả 4 kịch bản**:
    1. **Bind sai địa chỉ (`127.0.0.1` vs `0.0.0.0`)**: chạy API trong một container hoặc namespace riêng bind `127.0.0.1`, gọi từ bên ngoài bị `Connection refused`, dùng `ss -tlnp` để phát hiện và sửa.
    2. **Xung đột port (`Address already in use`)**: cho một process giữ trước port mục tiêu rồi khởi động API, đọc lỗi ở `journalctl` và truy vết PID đang chiếm port bằng `ss -tlnp` / `lsof`.
    3. **Lỗi phân giải DNS / sai `/etc/hosts`**: giả lập mapping sai tên miền hoặc resolver không phản hồi trong container sandbox, dùng `dig` và `curl -v` để phát hiện sự lệch giữa DNS thật và host local.
    4. **Service crash loop do thiếu `EnvironmentFile` hoặc sai quyền đọc**: sửa đường dẫn hoặc quyền file env/thực thi khiến `systemd` hoặc tiến trình thoát ngay khi khởi động, dùng `systemctl status` và `journalctl -xeu` để tìm đúng lỗi gốc.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Hoàn thành ghi chép Runbook cho cả 4 kịch bản lỗi kèm output lệnh chứng minh.
  - *Câu hỏi 1*: Khi `curl` báo `Connection refused` khác gì với khi `curl` bị treo mãi rồi `Connection timed out`?
  - *Câu hỏi 2*: Nếu `systemctl status` chỉ hiện `status=203/EXEC`, nguyên nhân thường nằm ở đâu?

#### Phiên 2.5 — Đóng gói Lab 02, Pull Request & Ghi Nhật ký Tuần 2 (~2 giờ)
- **Môi trường**: WSL2 + GitHub.
- **Đọc Docs & Lý thuyết (30%)**:
  - Rà soát cấu trúc Runbook sự cố (Triệu chứng → Lệnh kiểm tra → Nguyên nhân gốc → Khắc phục → Phòng ngừa).
- **Thực hành (70%)**:
  1. Đóng gói mã nguồn Python API tối giản, `ops-lab-api.service` mẫu (dùng placeholder an toàn), và Runbook 4 kịch bản debug vào `labs/linux-ops-lab/lab-02-systemd-network/`.
  2. Push nhánh `feat/lab-02-systemd-network`, mở Pull Request, tự review theo checklist bảo mật và merge vào `main`.
  3. Cập nhật [LEARNING_LOG.md](../LEARNING_LOG.md): thêm 1 dòng Tuần 02 vào bảng tiến độ và **ít nhất 1 mục Troubleshooting Log** từ lỗi bạn thực sự gặp hoặc debug trong tuần.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: PR Lab 02 đã merge vào `main`; `LEARNING_LOG.md` có cả Weekly Log và Troubleshooting Entry.
  - *Câu hỏi 1*: Vì sao trên server production luôn cần kiểm tra lại `ss -tlnp` ngay cả khi `systemctl is-active` đã báo `active (running)`?
  - *Câu hỏi 2*: Làm thế nào tránh việc một dịch vụ nội bộ vốn chỉ phục vụ reverse proxy lại vô tình mở công khai ra Internet?

---

### Tuần 3 — Security Hardening, Tunnel Bonus & Exit Criteria Drill (`Lab 03`)

> **Mục tiêu tuần**: Biết đánh giá lỗ hổng cấu hình hệ điều hành thực tế (read-only audit); làm chủ kỹ thuật hardening SSH/UFW/fail2ban trong sandbox an toàn kèm quy trình cứu hộ khi tự khóa nhầm; tùy chọn cấu hình Cloudflare Tunnel; vượt qua bài kiểm tra tốt nghiệp Break-Fix Drill dưới 15 phút.

#### Phiên 3.1 — Read-Only Security Audit trên `vps-ops` (~2.5 giờ)
- **Môi trường**: `vps-ops` (**CHỈ ĐỌC — tuyệt đối không sửa file cấu hình hệ thống**).
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc mục OpenSSH Server & UFW trong *Ubuntu Server Docs*.
  - Nắm ý nghĩa các tham số trọng yếu trong `sshd_config`: `Port`, `PermitRootLogin`, `PasswordAuthentication`, `PubkeyAuthentication`, `KbdInteractiveAuthentication`, `AllowUsers`/`AllowGroups`, `MaxAuthTries`, `X11Forwarding`.
  - Hiểu nguyên tắc **Least Privilege** và **Default Deny Inbound** của tường lửa.
- **Thực hành (70%)**:
  1. Tạo nhánh `feat/lab-03-hardening`.
  2. Trên `vps-ops`, chỉ chạy các lệnh kiểm tra không làm thay đổi trạng thái hệ thống:
     - `sudo sshd -T` (xem cấu hình hiệu lực thực tế của OpenSSH, lưu ý các file drop-in trong `/etc/ssh/sshd_config.d/`).
     - `sudo ufw status verbose` (hoặc `iptables -S` chỉ đọc nếu máy dùng iptables).
     - `ss -tlnp` (xem những port nào đang bind `0.0.0.0` hoặc `::` ra ngoài).
     - Kiểm tra danh sách user có shell đăng nhập (`/etc/passwd`) và nhóm có quyền `sudo`.
  3. Viết báo cáo `vps-audit-report.md` phân loại các điểm **Đã đạt** vs **Khoảng trống/Đề xuất cải thiện** theo mức độ rủi ro (High/Medium/Low). **Bắt buộc che toàn bộ IP, `<SSH_PORT>` và tên user/dịch vụ khác**.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Có file `vps-audit-report.md` hoàn chỉnh, không thay đổi bất kỳ cấu hình nào trên `vps-ops`, không lộ thông tin nhạy cảm.
  - *Câu hỏi 1*: Tại sao nên dùng `sudo sshd -T` thay vì chỉ đọc file `/etc/ssh/sshd_config`?
  - *Câu hỏi 2*: Điểm nguy hiểm của cấu hình mặc định trong `/etc/ssh/sshd_config.d/` khi cài gói mới trên Ubuntu 24.04 là gì?

#### Phiên 3.2 — Thực hành Hardening thật trên Sandbox cô lập WSL2 (~3 giờ)
- **Môi trường**: Sandbox cô lập trên WSL2 (Docker Ubuntu container có SSH + UFW hoặc VM Ubuntu cục bộ).
- **Đọc Docs & Lý thuyết (30%)**:
  - Tìm hiểu cơ chế hoạt động của `UFW` (profile rule, thứ tự rule, nguy cơ khóa SSH khi `ufw enable` nếu chưa `ufw allow` port SSH trước) và `fail2ban` (jail, `bantime`, `findtime`, `maxretry`, theo dõi auth log / `systemd` backend).
  - Hiểu quy trình **Safe Rollout** khi đổi cấu hình SSH trên server thật: luôn giữ một phiên SSH đang kết nối mở + chạy `sshd -t` kiểm tra cú pháp trước khi reload + test đăng nhập từ terminal thứ hai trước khi đóng phiên cũ.
- **Thực hành (70%)**:
  1. Dựng môi trường sandbox Ubuntu trên WSL2.
  2. Thực hành đầy đủ quy trình hardening:
     - Tạo user `deploy` riêng, cấp key SSH `ed25519`, cấu hình quyền `.ssh` (`700`) và `authorized_keys` (`600`).
     - Hardening `sshd_config`: vô hiệu hóa `PermitRootLogin`, vô hiệu hóa `PasswordAuthentication`, giới hạn `AllowUsers deploy`, chạy `sshd -t` trước khi reload.
     - Cấu hình `UFW`: `default deny incoming`, `default allow outgoing`, mở đúng port SSH đã chọn, HTTP (`80`), HTTPS (`443`), bật `ufw enable` và kiểm chứng từ bên ngoài sandbox.
     - Cài đặt và kiểm tra cấu hình `fail2ban` bảo vệ SSH jail (quan sát `fail2ban-client status sshd` khi thử đăng nhập sai nhiều lần).
  3. Viết tài liệu **Hardening Checklist** và **Quy trình khôi phục nếu tự khóa nhầm quyền truy cập SSH** (qua Cloud Provider Serial/VNC Console, Rescue Mode, hoặc snapshot).
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Toàn bộ kịch bản hardening chạy đạt trong sandbox; checklist & recovery runbook rõ ràng, áp dụng được ngay khi sau này bạn sở hữu VPS riêng.
  - *Câu hỏi 1*: Nếu bạn chạy `ufw enable` trước khi chạy lệnh cho phép port SSH, điều gì sẽ xảy ra với phiên SSH hiện tại và các kết nối mới?
  - *Câu hỏi 2*: Tại sao không bao giờ chạy `systemctl restart ssh` ngay sau khi sửa `sshd_config` mà không chạy `sshd -t` và giữ sẵn 1 phiên SSH dự phòng?

#### Phiên 3.3 (Bonus) — Expose Service Lab an toàn qua Cloudflare Tunnel (~2.5 giờ)
- **Môi trường**: `vps-ops` (chỉ định tuyến vào `127.0.0.1:18080` của Lab 02) + Cloudflare Dashboard (`greensm-futurecare.cloud`).
- **Đọc Docs & Lý thuyết (30%)**:
  - Đọc *Cloudflare Tunnel Docs (Named Tunnels)*.
  - Hiểu cách `cloudflared` tạo kết nối **outbound** từ server tới Cloudflare Edge (giúp không cần mở bất kỳ port inbound nào trên `UFW` và ẩn hoàn toàn IP thật của server).
- **Thực hành (70%)**:
  *(Chỉ thực hiện sau khi hoàn thành Phiên 3.1 và 3.2; có thể chọn cài `cloudflared` chạy dưới `systemd` với `User=ops` hoặc qua cấu hình Named Tunnel độc lập)*:
  1. Tạo Named Tunnel trên Cloudflare Zero Trust dashboard, gắn bản ghi DNS cho một subdomain lab riêng (ví dụ `lab.greensm-futurecare.cloud`).
  2. Cấu hình ingress rule của Tunnel trỏ về `http://127.0.0.1:18080` (API của Lab 02 đang bind loopback).
  3. Kiểm tra từ WSL2: gọi `curl -v https://lab.greensm-futurecare.cloud/health` để xác nhận API trả `200` qua HTTPS hợp lệ, trong khi `ss -tlnp` trên `vps-ops` vẫn không hề mở port `18080` ra `0.0.0.0` và `UFW` không mở thêm port nào.
  4. **Lưu ý vệ sinh sau bài lab**: Tắt/xóa route hoặc dừng service tunnel nếu không còn nhu cầu giữ public URL cho API thử nghiệm.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Truy cập được `/health` qua HTTPS subdomain riêng mà không mở inbound port mới trên `vps-ops`.
  - *Câu hỏi 1*: So với việc mở port trên UFW và cấu hình Nginx trực tiếp, `cloudflared` khác ở hướng khởi tạo kết nối TCP như thế nào?
  - *Câu hỏi 2*: Nếu một kẻ tấn công biết IP thật của VPS dù bạn đã bật Cloudflare Proxy (hoặc Tunnel), họ có thể làm gì nếu firewall VPS vẫn mở port `80`/`443`/`18080` cho mọi IP?

#### Phiên 3.4 — Đóng gói Lab 03 & Merge PR (~1.5–2 giờ)
- **Môi trường**: WSL2 + GitHub.
- **Đọc Docs & Lý thuyết (30%)**:
  - Tự rà soát toàn bộ 3 thư mục trong `labs/linux-ops-lab/` dưới góc độ một kỹ sư khác lần đầu đọc repo.
- **Thực hành (70%)**:
  1. Hoàn thiện `labs/linux-ops-lab/lab-03-hardening/` (gồm `vps-audit-report.md`, `README.md` chứa Hardening Checklist + Recovery Procedure + ghi chú Bonus Cloudflare Tunnel nếu đã làm).
  2. Push nhánh `feat/lab-03-hardening`, mở PR, kiểm tra kỹ không rò rỉ dữ liệu nhạy cảm của `vps-ops`, rồi merge vào `main`.
- **Checkpoint & Tự kiểm tra**:
  - *Checkpoint*: Cả 3 nhánh Lab đã được merge sạch vào `main` qua PR.
  - *Câu hỏi 1*: Nếu vô tình commit một file chứa IP thật hoặc token lên nhánh feature rồi push lên GitHub, chỉ tạo một commit mới xóa dòng đó có đủ an toàn không? Tại sao?
  - *Câu hỏi 2*: Giữa `PasswordAuthentication no` và `fail2ban`, biện pháp nào giải quyết gốc rễ brute-force SSH và biện pháp nào đóng vai trò giảm nhiễu/phòng thủ theo lớp?

#### Phiên 3.5 — Exit Criteria: Break-Fix Drill (< 15 phút) (~2–3 giờ)
- **Môi trường**: Sandbox cô lập trên WSL2 (Docker Ubuntu hỗ trợ `systemd` hoặc VM local — **không chạy trên `vps-ops`**).
- **Quy tắc bài kiểm tra tốt nghiệp**:
  - Chuẩn bị một sandbox đang chạy giống môi trường Lab 02 + Lab 03 (có API service, kết nối mạng/port nội bộ, mount loopback dung lượng nhỏ để mô phỏng ổ đĩa).
  - Bố trí (hoặc nhờ AI Mentor tạo kịch bản ẩn nguyên nhân để bạn tự tìm trong điều kiện không xem trước đáp án) **tối thiểu 3 nhóm lỗi**:
    1. **Lỗi dịch vụ `systemd`**: service ở trạng thái `failed` hoặc crash loop (ví dụ sai `ExecStart`, thiếu `EnvironmentFile`, sai quyền user/file).
    2. **Lỗi mạng / Port / Firewall**: API bind sai interface hoặc port bị tiến trình khác chiếm, hoặc bị rule tường lửa chặn.
    3. **Lỗi tài nguyên hệ thống**: một mount loopback bị đầy 100% block hoặc cạn 100% inode (hoặc file log bị xóa nhưng tiến trình vẫn giữ file descriptor).
  - **Bấm giờ 15 phút**: Chỉ dùng bộ công cụ CLI chuẩn (`systemctl`, `journalctl`, `ss`, `curl`, `dig`, `df -h`, `df -i`, `du`, `lsof`, `ufw`) để chẩn đoán chính xác cả 3 nguyên nhân gốc và đưa hệ thống về trạng thái khỏe mạnh (`/health` trả HTTP `200`).
  - Sau khi hoàn thành, ghi lại toàn bộ quá trình xử lý vào [LEARNING_LOG.md](../LEARNING_LOG.md) và đánh dấu hoàn thành **Giai đoạn 1** trong [ROADMAP.md](../ROADMAP.md).

---

## 6. Nguồn Tài liệu Chính thống (Official Docs)

| Chủ đề | Tài liệu ưu tiên đọc trước |
| :--- | :--- |
| **Ubuntu Server & Bảo mật** | [Ubuntu Server Documentation](https://ubuntu.com/server/docs) |
| **Systemd & Journalctl** | `man systemd.service`, `man systemd.timer`, `man journalctl` trực tiếp trong terminal WSL2 hoặc [systemd freedesktop docs](https://www.freedesktop.org/software/systemd/man/latest/) |
| **Bash & ShellCheck** | [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) · [ShellCheck Wiki](https://www.shellcheck.net/wiki/) |
| **Git & Workflow** | [Pro Git Book (v2)](https://git-scm.com/book/en/v2) · [Conventional Commits](https://www.conventionalcommits.org/) |
| **Cloudflare Tunnel (Bonus)** | [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) |

---

## 7. Checklist Hoàn thành Giai đoạn 1 (Gate sang Giai đoạn 2)

Chỉ chuyển sang thiết kế `phases/phase-02.md` và khởi tạo repo riêng `opsdesk-ai` khi đạt toàn bộ các mốc sau:

- [ ] Đã đẩy `devops-mlops` lên GitHub và hoàn thành bài thực hành xử lý Merge/Rebase Conflict.
- [ ] **Lab 01** (`feat/lab-01-health-backup`): Bash script đạt `shellcheck`, chạy tự động bằng `systemd timer` dưới user `ops` trên `vps-ops`, PR đã merge vào `main`.
- [ ] **Lab 02** (`feat/lab-02-systemd-network`): Python API chạy ổn định qua `ops-lab-api.service` trên `127.0.0.1:18080`, hoàn thành Runbook 4 kịch bản debug, PR đã merge vào `main`.
- [ ] **Lab 03** (`feat/lab-03-hardening`): Hoàn thành Read-Only Security Audit trên `vps-ops` (không lộ IP/port thật), thực hành hardening SSH/UFW/fail2ban trên sandbox WSL2, có Checklist + Recovery Procedure, PR đã merge vào `main`.
- [ ] *(Tùy chọn Bonus)* Thử nghiệm thành công Cloudflare Named Tunnel trỏ về `127.0.0.1:18080` qua subdomain riêng.
- [ ] Vượt qua **Break-Fix Drill trong dưới 15 phút** trên sandbox cô lập và trả lời được các câu hỏi kiểm tra cơ chế với Mentor.
- [ ] Đã cập nhật đủ 3 tuần vào [LEARNING_LOG.md](../LEARNING_LOG.md) (kèm ít nhất 1–2 Troubleshooting Entries) và tick `[x]` mục **Giai đoạn 1** trong [ROADMAP.md](../ROADMAP.md).
