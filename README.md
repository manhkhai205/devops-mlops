# DevOps → AWS Cloud → MLOps & LLMOps (Learning Hub)

Kho lưu trữ trung tâm (**Learning Hub Repo**) cho lộ trình tự học **33–36 tuần** (~7.5–9 tháng, 10–15 giờ/tuần) theo hướng thực chiến: nắm vững nền tảng **DevOps**, hạ tầng **AWS Cloud + Cloudflare**, cầu nối **Classical MLOps** và đi sâu vào **LLMOps / GenAI Infrastructure**.

## Điều hướng Tài liệu

| Tài liệu | Mục đích |
| :--- | :--- |
| [ROADMAP.md](./ROADMAP.md) | Khung lộ trình 8 giai đoạn, Tech Stack Matrix, Defer List, Cost Guardrails và nguồn Official Docs. |
| [PROJECTS.md](./PROJECTS.md) | Thiết kế 3 Mini-Labs nền tảng (`linux-ops-lab`) và lộ trình tiến hóa Dự án Xương Sống `OpsDesk AI` (`v0.1` → `v1.0`). |
| [SETUP.md](./SETUP.md) | Checklist chuẩn bị môi trường Ngày 0 và lộ trình cài công cụ theo từng giai đoạn (Just-in-Time). |
| [LEARNING_LOG.md](./LEARNING_LOG.md) | Nhật ký tiến độ hàng tuần và kho lưu câu chuyện Debug/Troubleshooting phục vụ phỏng vấn. |
| [AGENTS.md](./AGENTS.md) | Quy ước giao thức Active Mentor & luật an toàn chi phí/bảo mật cho AI coding agent trong repo này. |

## Cấu trúc Thư mục Dự kiến

```text
devops-mlops/                  # Learning Hub Repo (hiện tại)
├── AGENTS.md                  # Quy tắc làm việc cho AI Agent
├── .gitignore                 # Chặn secrets, tfstate, venv, model artifacts
├── README.md                  # Trang tổng quan này
├── ROADMAP.md                 # Lộ trình tổng thể 8 giai đoạn
├── PROJECTS.md                # Thiết kế Mini-Labs & kiến trúc OpsDesk AI
├── SETUP.md                   # Checklist cài đặt môi trường Ngày 0
├── LEARNING_LOG.md            # Nhật ký học & nhật ký xử lý sự cố
├── phases/                    # (Sẽ tạo dần) Kế hoạch tuần chi tiết cho từng giai đoạn
└── labs/
    └── linux-ops-lab/         # (Giai đoạn 1) 3 Mini-Labs Linux, Networking & Hardening
```

> **Lưu ý tách Repository**: Dự án flagship **OpsDesk AI** (bắt đầu từ Giai đoạn 2) sẽ được tạo ở một **GitHub repository riêng (`opsdesk-ai`)** để giữ portfolio code và hạ tầng sạch sẽ chuẩn doanh nghiệp.

## Bắt đầu nhanh trong 3 bước

1. **Hoàn thành Ngày 0**: Mở [SETUP.md](./SETUP.md) và đánh dấu xong toàn bộ checklist môi trường bắt buộc (WSL2, Docker, SSH VPS, AWS Budgets).
2. **Mở khóa Giai đoạn 1**: Yêu cầu thiết kế kế hoạch chi tiết cho Giai đoạn 1 (lưu vào `phases/phase-01.md`) và bắt đầu thực hành `labs/linux-ops-lab/`.
3. **Ghi log mỗi tuần**: Cuối tuần cập nhật [LEARNING_LOG.md](./LEARNING_LOG.md) và đánh dấu tiến độ trong [ROADMAP.md](./ROADMAP.md).
