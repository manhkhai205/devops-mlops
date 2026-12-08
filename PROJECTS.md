# Hệ thống Dự án Thực hành (Mini-Labs & OpsDesk AI Flagship)

Tài liệu này mô tả hệ thống dự án đi kèm lộ trình trong [ROADMAP.md](./ROADMAP.md), được thiết kế theo mô hình **Hybrid**: tách gọn phần nền tảng quản trị hệ thống thành mini-labs riêng ở Giai đoạn 1 (lưu tại `labs/linux-ops-lab/` trong chính **Learning Hub Repo** này), sau đó dồn toàn bộ DevOps, Cloud, Classical MLOps và LLMOps vào **1 Dự án Xương Sống tiến hóa liên tục** (`OpsDesk AI`) nằm ở một **GitHub repository riêng** cho sạch portfolio.

---

## 1. Chiến lược Dự án (Hybrid Strategy)

| Giai đoạn | Dự án & Vị trí lưu trữ | Lý do thiết kế |
| :--- | :--- | :--- |
| **Giai đoạn 1** | **Mini-Labs: `linux-ops-lab`** *(trong Learning Hub Repo)* | Rèn kỹ năng Linux, Networking, Bash và Git trên server sạch mà chưa cần gánh code ứng dụng phức tạp. |
| **Giai đoạn 2 → 8** | **Flagship: `OpsDesk AI`** *(tách thành GitHub Repo riêng)* | Mọi mảnh ghép hạ tầng, CI/CD, AWS, K8s, Classical MLOps và LLMOps phục vụ một sản phẩm thực tế; repo riêng giúp nhà tuyển dụng xem thẳng cấu trúc code chuẩn production không bị lẫn ghi chú học tập. |

---

## 2. Phần A — Mini-Labs Nền tảng (Giai đoạn 1: `linux-ops-lab`)

Mục tiêu của `linux-ops-lab` là đóng gói các bài thực hành vận hành Ubuntu VPS thành một repository sạch sẽ, có tài liệu rõ ràng:

1. **Lab 01 — Server Health & Backup Automation**
   - Viết Bash script thu thập chỉ số CPU, RAM, Disk, tình trạng dịch vụ `systemd` và nén backup thư mục cấu hình có xoay vòng log theo ngày (`logrotate` hoặc tự dọn bản cũ).
   - Chạy định kỳ bằng `systemd timer` hoặc `cron`, xuất báo cáo ra log chuẩn.
2. **Lab 02 — Systemd Service & Network Troubleshooting**
   - Triển khai một Python API tối giản chạy dưới quyền user riêng thông qua `systemd` unit file (tự khởi động lại khi crash).
   - Thực hành chẩn đoán chuỗi lỗi kết nối mạng (bind sai `127.0.0.1` vs `0.0.0.0`, port bị chiếm, DNS sai, firewall chặn) bằng `ss`, `curl`, `dig`, `journalctl`.
3. **Lab 03 — Ubuntu VPS Security Hardening**
   - Tách user `deploy`, vô hiệu hóa SSH password & root login, cấu hình tường lửa `UFW` chỉ mở đúng port cần thiết (`SSH`, `HTTP`, `HTTPS`); thử nghiệm thêm cách expose một service nội bộ an toàn qua `Cloudflare Tunnel` mà không mở port public trên firewall.
   - Ghi lại checklist hardening và quy trình khôi phục nếu tự khóa nhầm quyền truy cập.

---

## 3. Phần B — Dự án Xương Sống: OpsDesk AI

### Bài toán thực tế (AI Customer Support & Internal Knowledge Platform)
**OpsDesk AI** là nền tảng hỗ trợ khách hàng và tra cứu tri thức nội bộ doanh nghiệp:
- Khi có ticket hoặc câu hỏi mới gửi tới hệ thống, **Classical ML Router** tự động phân loại loại yêu cầu (`Spam`, `Billing`, `Technical`, `Urgent`), giúp lọc nhiễu và tiết kiệm chi phí không đẩy rác sang LLM.
- Với các câu hỏi hợp lệ, luồng **RAG + Guardrails** kiểm tra & che giấu thông tin nhạy cảm (PII), chặn prompt injection, truy xuất tài liệu nội bộ kèm trích dẫn nguồn, sau đó định tuyến qua **LiteLLM Gateway** tới nhà cung cấp LLM phù hợp nhất.
- Toàn bộ hạ tầng chạy trên **Container / AWS / Kubernetes**, được tự động kiểm thử chất lượng bằng **Eval Quality Gate** và giám sát đồng bộ cả tầng hệ thống (**Prometheus / Grafana / Loki**) lẫn tầng AI (**Langfuse / MLflow / Evidently**).

### Kiến trúc mục tiêu phiên bản `v1.0`

```mermaid
flowchart TD
    user["User / Support Portal"] --> cf["Cloudflare Edge (DNS / SSL / WAF / Tunnel)"]
    cf --> edge["Nginx Ingress / AWS ALB (HTTPS / Rate Limit)"]
    edge --> api["FastAPI Backend (OpsDesk AI Core)"]

    subgraph ml_layer["Classical ML Layer (Giai đoạn 5)"]
        router["Ticket Intent and Spam Classifier"]
        mlops["MLflow Registry + DVC (S3 or R2) + Prefect + Evidently"]
        router -. "Models and Drift" .- mlops
    end

    subgraph llm_layer["RAG and LLMOps Layer (Giai đoạn 6 - 7)"]
        guard["Guardrails (PII Redaction and Prompt Injection Check)"]
        rag["Hybrid RAG Engine (BM25 + Dense Vector + Rerank)"]
        vdb["Vector DB (pgvector or Qdrant) + PostgreSQL + Redis Cache"]
        gw["LiteLLM Gateway (Routing / Fallback / Token Budget)"]
        providers["LLM Providers (Gemini / OpenRouter / Bedrock / Ollama / vLLM Lab)"]
        eval["CI Eval Gate (RAGAS / DeepEval)"]
    end

    subgraph obs_layer["Observability and Infra Layer (Giai đoạn 3 - 4 - 8)"]
        infra["Terraform AWS (VPC / S3 / ECR / RDS) + Kubernetes (k3s / kind / EKS Demo)"]
        sys_obs["Prometheus + Grafana + Loki (Infra Metrics and Logs)"]
        ai_obs["Langfuse (RAG Traces / TTFT / Cost Analytics)"]
    end

    api --> router
    router --> guard
    guard --> rag
    rag <--> vdb
    rag --> gw
    gw --> providers
    api --> sys_obs
    rag --> ai_obs
    eval -. "Quality Gate in GitHub Actions" .-> api
```

---

### Tiến hóa Dự án qua từng Phiên bản (`v0.1` → `v1.0`)

| Phiên bản | Giai đoạn | Git Tag gợi ý | Thành phần bổ sung mới | Bằng chứng năng lực (Proof of Work) |
| :--- | :---: | :--- | :--- | :--- |
| **`v0.1`** | GĐ 2 | `v0.1-docker` | FastAPI (async, `uv`, `ruff`, `pytest`, `Alembic`, JSON logs) + PostgreSQL + Redis; Multi-stage Dockerfile, non-root user, Compose healthcheck, Trivy scan. | Ảnh Docker tối ưu dung lượng, pass unit test/migration và Trivy scan mức Critical/High, chạy ổn định qua `docker compose`. |
| **`v0.2`** | GĐ 2 | `v0.2-cicd-vps` | GitHub Actions CI/CD, GHCR image registry, tự động deploy lên Ubuntu VPS, Cloudflare DNS/WAF + Nginx Reverse Proxy + HTTPS Let's Encrypt, rollback tự động. | Push nhánh `main` tự chạy test → build → deploy HTTPS; ẩn IP VPS sau Cloudflare WAF; demo rollback khi deploy lỗi. |
| **`v0.3`** | GĐ 3 | `v0.3-aws-terraform` | Toàn bộ hạ tầng AWS (VPC, Subnets, IAM, S3, ECR, RDS, EC2/ECS, SSM/Secrets Manager) bằng Terraform modules + Remote State S3; GitHub OIDC → AWS IAM Role + Terraform CI checks. | Dựng lại toàn bộ môi trường AWS từ 0 bằng `terraform apply`, CI deploy không dùng static IAM key và dọn sạch bằng `terraform destroy`. |
| **`v0.4`** | GĐ 4 | `v0.4-k8s-observability` | Helm Chart triển khai lên `k3s`/`kind` + HPA autoscaling; demo Amazon EKS ngắn hạn; stack Prometheus + Grafana + Loki + `gitleaks`. | Load test kích hoạt HPA tự scale Pods; dashboard hiển thị đồng bộ CPU/RAM, HTTP latency và logs. |
| **`v0.5`** | GĐ 5 | `v0.5-classical-mlops` | Bộ phân loại Ticket (Scikit-learn/LightGBM), DVC + AWS S3 (hoặc Cloudflare R2), MLflow Tracking & Registry, Prefect pipeline, Evidently drift check & CT gate. | Tái lập chính xác model từ Git + `dvc pull`; CI/CT tự chặn promote nếu model mới kém hơn bản production. |
| **`v0.6`** | GĐ 6 | `v0.6-rag-gateway` | Pipeline ingest tài liệu + Vector DB (`pgvector`/`Qdrant`) + Hybrid Search + Rerank + LiteLLM Gateway + Redis cache + Ollama local. | API trả lời kèm trích dẫn nguồn; tự động failover khi provider chính lỗi; cache giảm latency rõ rệt. |
| **`v0.7`** | GĐ 7 | `v0.7-llmops-eval` | Langfuse end-to-end tracing, Eval pipeline (`RAGAS`/`DeepEval`) làm CI gate, Guardrails (PII/Injection), lab GPU `vLLM` benchmark. | CI chặn PR làm tụt điểm Faithfulness; chặn mẫu tấn công PII/Prompt Injection; báo cáo benchmark `vLLM`. |
| **`v1.0`** | GĐ 8 | `v1.0-production` | Full integration, Chaos & Rollback Drills, FinOps cost dashboard (AWS + LLM), ADR documents (so sánh LiteLLM vs Cloudflare AI Gateway, S3 vs R2), Incident Runbooks, Demo Video. | Vượt qua 100% 5 kịch bản Chaos Drills; repo đạt chuẩn portfolio phỏng vấn Senior/Hiring Manager review. |

---

### Cấu trúc Repository & Quy ước Quản lý Phiên bản

Để dự án không bị rối khi phình to qua 8 giai đoạn, khi bắt đầu Giai đoạn 2 bạn nên tạo **repository GitHub riêng tên `opsdesk-ai`** (tách biệt với Learning Hub Repo) và tổ chức rõ ranh giới theo từng lớp (nên kèm file `AGENTS.md` riêng cho repo đó):

```text
opsdesk-ai/
├── services/
│   ├── api/                 # FastAPI backend, Guardrails, RAG engine, ML router client
│   ├── ml-classifier/       # Classical ML training, evaluation, Prefect flows (GĐ 5)
│   └── eval/                # Golden dataset, RAGAS/DeepEval scripts (GĐ 7)
├── gateway/                 # Cấu hình LiteLLM Proxy (routing, fallback, budgets) (GĐ 6)
├── infra/
│   ├── docker/              # Dockerfiles, Compose files cho local/VPS (GĐ 2)
│   ├── terraform/           # AWS modules: vpc, iam, s3, ecr, rds, eks-demo (GĐ 3–4)
│   └── helm/                # Helm charts cho OpsDesk AI & monitoring (GĐ 4)
├── monitoring/              # Prometheus rules, Grafana dashboards, Loki config (GĐ 4, 8)
├── .github/workflows/       # CI/CD pipelines, ML CT gate, LLM Eval gate
├── docs/
│   ├── architecture/        # Sơ đồ kiến trúc qua các phiên bản
│   ├── adr/                 # Architecture Decision Records (GĐ 8)
│   └── runbooks/            # Quy trình xử lý sự cố & khôi phục (GĐ 4, 8)
└── README.md                # Portfolio overview, cách chạy local/cloud, link demo video
```

- **Quy ước Git Tags**: Sau khi hoàn thành Exit Criteria của mỗi giai đoạn, tạo một **annotated Git tag** (`v0.1-docker` đến `v1.0-production`) để nhà tuyển dụng hoặc chính bạn có thể quay lại xem sự trưởng thành của hệ thống qua từng mốc.

---

## 4. Năm Kịch bản Kiểm thử Production & Chaos Drills (Giai đoạn 8)

Trước khi gắn nhãn `v1.0-production`, hệ thống phải tự chứng minh khả năng chịu lỗi qua 5 bài diễn tập thực tế:

1. **Broken Deployment Rollback**: Cố tình đẩy một cấu hình/code lỗi lên môi trường chạy chính → healthcheck phát hiện thất bại và pipeline/Helm tự động rollback về phiên bản ổn định trước đó mà không làm gián đoạn dịch vụ lâu.
2. **Degraded Classical Model Gate**: Huấn luyện một phiên bản Ticket Classifier bị giảm F1-score (hoặc dữ liệu bị skew) → pipeline MLflow/Prefect tự động chặn bước promote lên alias `production`, đồng thời chứng minh khả năng chuyển ngược alias model.
3. **LLM Prompt/RAG Regression Gate**: Thay đổi prompt hoặc thông số chunking làm tụt điểm trung thực ngữ cảnh (Faithfulness) → GitHub Actions Eval Gate (`RAGAS`/`DeepEval`) báo lỗi và chặn merge Pull Request.
4. **LLM Provider Outage Failover**: Giả lập API nhà cung cấp LLM chính bị sập hoặc trả lỗi 429 liên tục → `LiteLLM Gateway` tự động chuyển hướng sang nhà cung cấp dự phòng (hoặc `Ollama` local) và ghi nhận cảnh báo trên Grafana/Langfuse.
5. **Security Guardrails & Disaster Recovery**: Gửi câu hỏi chứa thông tin nhạy cảm (PII) và mẫu Prompt Injection → lớp Guardrails phát hiện/che giấu hoặc từ chối đúng quy tắc; đồng thời thực hiện backup và restore toàn bộ PostgreSQL + Vector DB vào môi trường sạch thành công.
