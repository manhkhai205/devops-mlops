# Lộ trình Học DevOps → AWS Cloud → MLOps & LLMOps

Tài liệu này là **khung lộ trình tổng thể** (cấp độ giai đoạn, kiến thức trọng tâm, công cụ, sản phẩm đầu ra và tiêu chí hoàn thành). Thiết kế chi tiết từng tuần và bài lab cụ thể sẽ được triển khai riêng khi bạn bắt đầu từng giai đoạn.

---

## 1. Hồ sơ mục tiêu & Chiến lược học

| Hạng mục | Định hướng đã chốt |
| :--- | :--- |
| **Mục tiêu đầu ra** | Đủ chuẩn doanh nghiệp để ứng tuyển **Junior / Fresher DevOps – Cloud – MLOps Engineer**, chứng minh năng lực qua dự án thực tế làm portfolio. |
| **Điểm xuất phát** | Đã biết Linux/SSH trên Ubuntu VPS và Docker Compose cơ bản; đang học Python, NumPy, Pandas, ML cơ bản. Cloud, CI/CD, Kubernetes, MLOps/LLMOps bắt đầu từ nền tảng. |
| **Thời lượng & nhịp độ** | **33–36 tuần** (~7.5–9 tháng) với **10–15 giờ/tuần** (nguyên tắc: 30% học kiến thức & đọc docs / 70% thực hành & dự án). |
| **Cloud & Hạ tầng** | **AWS** làm Cloud chính + **Cloudflare** (DNS, SSL/WAF, Tunnel, R2) làm lớp Edge Network & Security miễn phí + **Ubuntu VPS / WSL2** làm môi trường lab chạy 24/7. Học Kubernetes thực chiến trên lab miễn phí (`kind`/`k3s`), demo Amazon EKS ngắn hạn bằng Terraform rồi `destroy`. |
| **Định hướng MLOps** | Nghiêng mạnh về **LLMOps / GenAI Infrastructure**, đi qua một giai đoạn cầu nối **Classical MLOps gọn (4 tuần)** trước khi đi sâu vào RAG, LLM Gateway, Eval, Tracing, Guardrails và GPU Serving. |
| **Chiến lược Compute LLM** | Kết hợp **API miễn phí/giá rẻ** (Gemini / OpenRouter / AWS Bedrock) + **LiteLLM Gateway** + chạy model nhỏ local bằng **Ollama (Docker)** + thuê **Cloud GPU ngắn hạn** vài giờ để lab `vLLM` và benchmark. |
| **Mô hình dự án & Repo** | **Hybrid**: Kho học tập hiện tại (**Learning Hub Repo**) lưu lộ trình, kế hoạch chi tiết (`phases/`), nhật ký học và mini-lab (`labs/linux-ops-lab`); còn **Dự án Xương Sống (`OpsDesk AI`)** sẽ được tách thành một **GitHub repository riêng** sạch sẽ để làm portfolio (`v0.1` → `v1.0`), xem chi tiết tại [PROJECTS.md](./PROJECTS.md). |

### Ba môi trường thực hành song song

1. **Máy cá nhân (Windows + WSL2 Ubuntu)**: Viết code, chạy `Docker`, cụm Kubernetes local (`kind`/`k3s`), `Ollama`, `Terraform CLI` và kiểm thử trước khi đẩy lên server.
2. **Ubuntu VPS (Lab chạy 24/7)**: Thực hành Linux production, `systemd`, `UFW`, `Nginx`, `HTTPS`, deploy tự động từ GitHub Actions, và chạy stack monitoring chi phí thấp.
3. **AWS Cloud + GPU ngắn hạn**: Thực hành hạ tầng Cloud thật (`IAM`, `VPC`, `S3`, `ECR`, `EC2`, `ALB`, `RDS`, `ECS`, `CloudWatch`), quản lý bằng `Terraform` theo kỷ luật dựng xong là `destroy`; thuê GPU Cloud theo giờ ở Giai đoạn 7 để thực hành `vLLM`.

---

## 2. Tổng quan 8 Giai đoạn

```mermaid
flowchart LR
    subgraph T1["Nhánh 1: DevOps & Cloud Foundation (Tuần 1–18)"]
        P1["Giai đoạn 1: Linux, Networking & Automation (3 tuần)"]
        P2["Giai đoạn 2: Production Containers & CI/CD (4 tuần)"]
        P3["Giai đoạn 3: AWS Cloud Core & Terraform IaC (5 tuần)"]
        P4["Giai đoạn 4: Kubernetes & Observability (5–6 tuần)"]
        P1 --> P2 --> P3 --> P4
    end

    subgraph T2["Nhánh 2: Classical MLOps Bridge (Tuần 19–22)"]
        P5["Giai đoạn 5: Classical ML Pipeline, MLflow & DVC (4 tuần)"]
    end

    subgraph T3["Nhánh 3: LLMOps & Production Capstone (Tuần 23–36)"]
        P6["Giai đoạn 6: RAG Systems & LiteLLM Gateway (5 tuần)"]
        P7["Giai đoạn 7: Eval, Tracing, Guardrails & vLLM (4–5 tuần)"]
        P8["Giai đoạn 8: Hardening, Chaos Drills & Portfolio (3–4 tuần)"]
        P6 --> P7 --> P8
    end

    P4 --> P5 --> P6
```

| Giai đoạn | Thời lượng | Trụ cột chính | Sản phẩm liên kết ([PROJECTS.md](./PROJECTS.md)) |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1** | Tuần 1–3 (3 tuần) | Linux Production, Networking & Automation | `linux-ops-lab` (3 Mini-Labs) |
| **Giai đoạn 2** | Tuần 4–7 (4 tuần) | Production Containers, CI/CD & Reverse Proxy | **OpsDesk AI `v0.1` → `v0.2`** |
| **Giai đoạn 3** | Tuần 8–12 (5 tuần) | AWS Cloud Core & Infrastructure as Code (Terraform) | **OpsDesk AI `v0.3`** |
| **Giai đoạn 4** | Tuần 13–18 (5–6 tuần) | Kubernetes Thực chiến, EKS Demo & Observability | **OpsDesk AI `v0.4`** |
| **Giai đoạn 5** | Tuần 19–22 (4 tuần) | Classical ML Engineering & MLOps Bridge | **OpsDesk AI `v0.5`** |
| **Giai đoạn 6** | Tuần 23–27 (5 tuần) | GenAI / RAG Systems & LLM Gateway | **OpsDesk AI `v0.6`** |
| **Giai đoạn 7** | Tuần 28–32 (4–5 tuần) | LLMOps: Eval, Tracing, Guardrails & GPU Serving | **OpsDesk AI `v0.7`** |
| **Giai đoạn 8** | Tuần 33–36 (3–4 tuần) | Production Hardening, Chaos Drills & Portfolio | **OpsDesk AI `v1.0`** |

> **Lưu ý về tổng thời gian**: Tổng số tuần cộng dồn linh hoạt từ **33 đến 36 tuần** tùy tốc độ làm lab ở Giai đoạn 4, 7 và 8.

---

## 3. Khung chi tiết từng Giai đoạn

### Giai đoạn 1 — Linux Production, Networking & Automation
- **Thời lượng**: Tuần 1–3 (3 tuần)
- **Mục tiêu**: Vượt qua mức "dùng được lệnh cơ bản" để tự tin troubleshoot sự cố hệ thống, mạng, dịch vụ và tự động hóa tác vụ trên Ubuntu Server mà không phụ thuộc tutorial.
- **Kiến thức cần học**:
  - Linux internals cho vận hành: quản lý tiến trình, I/O, disk/inode, `systemd` unit files, `journalctl` log filtering, quyền hạn & `sudoers`.
  - Networking thực chiến: mô hình TCP/IP, DNS resolution, HTTP/HTTPS & TLS handshake, ports/sockets (`ss`), routing, firewall (`UFW`/`iptables` cơ bản).
  - Bảo mật truy cập SSH (key-based auth, vô hiệu hóa root/password login, fail2ban cơ bản); làm quen tùy chọn **Cloudflare Tunnel (`cloudflared`)** để expose dịch vụ lab trên WSL2/VPS qua HTTPS mà không cần mở thêm port trực tiếp trên firewall.
  - Bash scripting bài bản: biến, vòng lặp, hàm, `set -euo pipefail`, exit codes, cron/systemd timers.
  - Git workflow trong team: branching strategy, rebase vs merge, xử lý conflict, chuẩn hóa Pull Request & Conventional Commits.
- **Công cụ trọng tâm**: `Ubuntu Linux`, `systemd`, `journalctl`, `ss`/`curl`/`dig`/`tcpdump`, `UFW`, `Cloudflare Tunnel` (tùy chọn), `Bash`, `Git/GitHub`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Hoàn thành repo `linux-ops-lab` gồm 3 mini-labs về tự động hóa giám sát/backup, debug dịch vụ & mạng, và hardening VPS.
  - **Exit Criteria**: SSH vào một VPS bị lỗi giả lập (service không chạy, port bị chặn, đầy ổ đĩa) và chẩn đoán đúng nguyên nhân gốc trong vòng dưới 15 phút.

---

### Giai đoạn 2 — Production Containers & CI/CD Foundation
- **Thời lượng**: Tuần 4–7 (4 tuần)
- **Mục tiêu**: Đóng gói ứng dụng chuẩn production (nhẹ, an toàn, tái lập được) và thiết lập pipeline CI/CD tự động test, scan, build và deploy không chạm tay lên VPS qua HTTPS.
- **Kiến thức cần học**:
  - **Python Engineering cho Production**: quản lý môi trường & dependencies tái lập bằng `uv` (`pyproject.toml`), lint/format với `ruff`, unit & API testing với `pytest`, database schema migrations với `Alembic`, chuẩn hóa lệnh chạy qua `Makefile`, structured JSON logging và `async/await` cho FastAPI (nền tảng cho các tác vụ I/O-bound với LLM về sau).
  - Docker nâng cao: cấu trúc layers & build cache, multi-stage builds, non-root user, distroless/slim base images, `.dockerignore`.
  - Docker Compose nâng cao: custom bridge networks, named volumes, `healthcheck`, `depends_on` có điều kiện, resource limits (`cpus`, `memory`), log rotation.
  - Bảo mật container: quét lỗ hổng image, quản lý biến môi trường & secrets tách biệt dev/prod.
  - CI với GitHub Actions: workflow, matrix, caching, linting, unit/integration testing, build & tag image theo Git SHA, đẩy lên Container Registry (`GHCR`).
  - CD tự động lên VPS: triển khai qua SSH có kiểm tra `/health`, chiến lược rollback nhanh về tag image trước khi deploy lỗi.
  - Reverse Proxy & Edge Security: `Nginx` làm reverse proxy, cấp phát & gia hạn chứng chỉ SSL/TLS tự động (`Let's Encrypt`), HTTP security headers và rate limiting cơ bản; kết hợp **Cloudflare** (DNS, Proxy ẩn IP thật của VPS, SSL/TLS Edge, WAF & Rate Limiting cơ bản).
- **Công cụ trọng tâm**: `uv`, `ruff`, `pytest`, `Alembic`, `Makefile`, `Docker`, `Docker Compose`, `Trivy`, `GitHub Actions`, `GHCR`, `Nginx`, `Certbot / Let's Encrypt`, `Cloudflare (DNS/WAF/Tunnel)`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.1`** (API + PostgreSQL + Redis đóng gói chuẩn production) và **`v0.2`** (tự động CI/CD lên VPS chạy domain HTTPS đi qua lớp Cloudflare DNS/WAF + Nginx).
  - **Exit Criteria**: Push một commit lên nhánh `main` → GitHub Actions tự chạy test, scan lỗ hổng, build image, deploy lên VPS và pass healthcheck HTTPS; rollback thành công khi cố tình đẩy bản lỗi.

---

### Giai đoạn 3 — AWS Cloud Core & Infrastructure as Code
- **Thời lượng**: Tuần 8–12 (5 tuần)
- **Mục tiêu**: Thiết kế và triển khai hạ tầng ứng dụng trên AWS một cách bài bản bằng code (`Terraform`), nắm chắc mạng Cloud, bảo mật danh tính và kiểm soát chặt chi phí.
- **Kiến thức cần học**:
  - Quản trị tài khoản & bảo mật AWS: `IAM` (Users, Roles, Policies, Principle of Least Privilege, IAM Instance Profile), MFA, **AWS Budgets & Billing Alarms**.
  - Thiết kế mạng AWS (`VPC`): CIDR block, Public/Private Subnets, Internet Gateway, NAT Gateway (hiểu chi phí và phương án thay thế trong lab), Route Tables, Security Groups vs NACLs.
  - Dịch vụ Compute, Storage & Database lõi: `EC2`, `ALB` (Application Load Balancer + Target Groups), `S3` (bucket policies, lifecycle, versioning), `ECR`, `RDS PostgreSQL`, `SSM Parameter Store` / `Secrets Manager`, `ECS` cơ bản (Task Definition, Service) và `CloudWatch` Logs/Metrics.
  - Infrastructure as Code với `Terraform`: HCL syntax, Providers, Resources, Data Sources, Variables/Outputs, Modules tái sử dụng, **Remote State trên S3** + State Locking, tách môi trường `dev`/`prod`, quy trình `plan` → `apply` → `destroy`.
  - **DevSecOps cho Cloud CI**: xác thực từ GitHub Actions sang AWS bằng **GitHub OIDC → IAM Role** (cấp token tạm thời, không lưu static `AWS_ACCESS_KEY_ID` dài hạn trong secrets) và kiểm tra IaC tự động trong CI (`terraform fmt -check`, `terraform validate`, `tflint` cơ bản).
- **Công cụ trọng tâm**: `AWS CLI`, `Terraform`, `tflint`, `GitHub OIDC`, `AWS IAM`, `VPC`, `EC2`, `ALB`, `S3`, `ECR`, `RDS`, `SSM/Secrets Manager`, `ECS`, `CloudWatch`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.3`**: toàn bộ hạ tầng AWS (VPC, Security Groups, ECR, S3, RDS/EC2 hoặc ECS) được khai báo 100% bằng Terraform modules và có thể dựng lên / xóa sạch bằng một lệnh.
  - **Exit Criteria**: Không tạo tài nguyên thủ công qua Console ở bản nộp cuối; triển khai thành công API lên AWS từ Terraform và thực hiện `terraform destroy` sạch sẽ không để sót tài nguyên phát sinh bill.

---

### Giai đoạn 4 — Kubernetes Thực chiến & Observability Stack
- **Thời lượng**: Tuần 13–18 (5–6 tuần)
- **Mục tiêu**: Thành thạo vận hành workload trên Kubernetes qua môi trường lab miễn phí, làm chủ demo EKS ngắn hạn bằng Terraform, và xây dựng hệ thống giám sát/cảnh báo/bảo mật toàn diện.
- **Kiến thức cần học**:
  - Kiến trúc Kubernetes & Core Objects: Control Plane vs Worker Nodes, `Pod`, `Deployment`, `ReplicaSet`, `Service` (ClusterIP/NodePort), `Ingress`, `ConfigMap`, `Secret`.
  - Vận hành production trên K8s: `liveness`/`readiness`/`startup` probes, resource `requests`/`limits`, **HPA** (Horizontal Pod Autoscaler) kèm kiểm thử tải bằng **Locust / k6**, PersistentVolumes (`PV`/`PVC`), `RBAC` cơ bản.
  - Đóng gói & triển khai ứng dụng K8s với **Helm** (Chart structure, `values.yaml` theo môi trường, upgrade & rollback release).
  - Triển khai Amazon EKS thực tế: dùng Terraform dựng cụm EKS ngắn hạn, push image lên ECR, deploy Helm chart, kiểm tra hoạt động và `terraform destroy` ngay sau bài lab.
  - Observability Stack: Metrics (`Prometheus` + node/app exporters), Visualization (`Grafana` dashboards), Centralized Logging (`Loki` + `Promtail`), Alerting rules và nhập môn `OpenTelemetry` tracing.
  - Security & Reliability: quét secrets rò rỉ trong Git (`gitleaks`), quy trình backup & restore PostgreSQL/Volume, viết Incident Runbook.
- **Công cụ trọng tâm**: `kind` / `k3s`, `kubectl`, `Helm`, `Amazon EKS` (demo), `Locust` / `k6`, `Prometheus`, `Grafana`, `Loki`, `OpenTelemetry` (cơ bản), `gitleaks`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.4`**: đóng gói thành Helm Chart chạy ổn định trên cụm K8s với đầy đủ metrics, centralized logs, cảnh báo tự động và kịch bản HPA scale khi tải tăng.
  - **Exit Criteria**: Cài đặt toàn bộ app + monitoring stack lên cụm `k3s`/`kind` bằng Helm, giả lập stress test thấy HPA tự tăng số Pod, và chứng minh log + metric hiển thị đồng bộ trên Grafana; có bằng chứng Terraform apply/destroy thành công cụm EKS demo.

---

### Giai đoạn 5 — Classical ML Engineering & MLOps Bridge
- **Thời lượng**: Tuần 19–22 (4 tuần)
- **Mục tiêu**: Xây dựng nền móng vững chắc về vòng đời dữ liệu và mô hình ML truyền thống (reproducibility, tracking, versioning, orchestration, drift & continuous training) trước khi chuyển sang hệ thống GenAI.
- **Kiến thức cần học**:
  - Chuẩn hóa code ML cho production: tách module Ingestion → Validation → Preprocessing → Training → Evaluation → Inference; quản lý cấu hình bằng YAML; chống Data Leakage và đảm bảo random seed tái lập.
  - Huấn luyện mô hình nhẹ cho bài toán thực tế (phân loại intent/spam/mức độ ưu tiên support ticket) bằng `Scikit-learn` / `LightGBM`; làm quen kéo dataset chuẩn từ **Hugging Face Hub** (`datasets`).
  - Versioning dữ liệu & artifacts với **DVC** kết hợp remote storage trên **AWS S3** (hoặc **Cloudflare R2** — tương thích chuẩn S3 và miễn phí egress 0 USD cho môi trường lab chạy 24/7).
  - Quản lý thí nghiệm & vòng đời model với **MLflow**: Experiment Tracking (params, metrics, artifacts) và **MLflow Model Registry** (quản lý versions, aliases `staging`/`production`).
  - Điều phối pipeline bằng **Prefect**: xây dựng flow, task dependencies, retry, schedule và logging.
  - Giám sát mô hình & Continuous Training (CT): phát hiện **Data Drift / Prediction Drift** bằng **Evidently**, thiết lập CI/CD/CT tự động đánh giá model mới với model đang chạy và chỉ promote nếu vượt ngưỡng metric.
- **Công cụ trọng tâm**: `Python`, `Scikit-learn`, `LightGBM`, `Hugging Face datasets`, `DVC` + `AWS S3` / `Cloudflare R2`, `MLflow`, `Prefect`, `Evidently`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.5`**: tích hợp microservice phân loại & định tuyến ticket thông minh (Spam / Technical / Billing / Urgent) trước khi đẩy qua lớp LLM.
  - **Exit Criteria**: Tái lập được chính xác một phiên bản model cũ từ Git commit + `dvc pull` + MLflow Registry; pipeline tự chặn model mới có F1-score thấp hơn bản production và hỗ trợ rollback tức thì.

---

### Giai đoạn 6 — GenAI / RAG Systems & LLM Gateway
- **Thời lượng**: Tuần 23–27 (5 tuần)
- **Mục tiêu**: Thiết kế và triển khai phần lõi hệ thống GenAI/RAG theo chuẩn kỹ thuật phần mềm (có kiểm soát kiến trúc, caching, định tuyến đa mô hình và tối ưu chi phí), không dừng ở mức gọi API đơn lẻ.
- **Kiến thức cần học**:
  - Kiến trúc Ingestion & Indexing: parse tài liệu (Markdown/PDF), chiến lược chunking, gắn metadata cho phân quyền/lọc nguồn, cập nhật tăng trưởng (incremental indexing) tránh trùng lặp.
  - Embeddings & Vector Search: lưu trữ vector trong `pgvector` hoặc `Qdrant`, **Hybrid Search** (BM25/keyword + dense vector), Reranking (`sentence-transformers`) để tăng độ chính xác ngữ cảnh, ép trích dẫn nguồn (citations).
  - Vận hành model từ **Hugging Face Hub**: đọc Model Card (license thương mại, VRAM, định dạng weights), quản lý `HF_TOKEN` an toàn và cache/mirror model weights vào volume/S3 để Pod không phải tải lại hàng GB khi khởi động lại.
  - Quản lý Prompt & Output có cấu trúc: prompt versioning tách khỏi code logic, ép schema đầu ra bằng `Pydantic` / JSON mode.
  - **LLM Gateway với LiteLLM**: chuẩn hóa 1 endpoint chung định tuyến qua nhiều nhà cung cấp (Gemini, OpenRouter, AWS Bedrock, Ollama local), cấu hình **Fallback** tự động khi provider lỗi/rate-limit, token rate limiting, theo dõi ngân sách theo project/user (tham khảo thêm **Cloudflare AI Gateway** để so sánh giải pháp managed vs self-hosted khi viết ADR ở Giai đoạn 8).
  - Tối ưu hiệu năng & chi phí: **Semantic / Response Caching** với Redis; triển khai model nhỏ chạy local bằng **Ollama** trong Docker để phát triển và chạy test offline miễn phí.
- **Công cụ trọng tâm**: `FastAPI`, `pgvector` hoặc `Qdrant`, `Hugging Face Hub` (`sentence-transformers`), `LiteLLM Proxy`, `Ollama`, `Redis`, `Gemini / OpenRouter / AWS Bedrock APIs`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.6`**: hệ thống RAG hỏi đáp tài liệu nội bộ & hỗ trợ khách hàng đi qua LiteLLM Gateway (kết hợp bộ phân loại Classical ML ở Giai đoạn 5 để định tuyến câu hỏi).
  - **Exit Criteria**: Khi ngắt kết nối hoặc giả lập lỗi 429 ở provider chính, LiteLLM tự động fallback sang provider dự phòng hoặc Ollama local mà API không chết; cache Redis trả về phản hồi lặp lại với độ trễ giảm rõ rệt.

---

### Giai đoạn 7 — LLMOps Production: Eval, Tracing, Guardrails & GPU Serving
- **Thời lượng**: Tuần 28–32 (4–5 tuần)
- **Mục tiêu**: Nâng cấp hệ thống GenAI từ mức "chạy được" lên mức **Production LLMOps** — đo lường được chất lượng câu trả lời, truy vết chi tiết từng bước RAG, bảo vệ hệ thống trước tấn công/rò rỉ dữ liệu và hiểu vận hành tự host LLM trên GPU.
- **Kiến thức cần học**:
  - **LLM Observability & Tracing** với **Langfuse**: ghi vết đầy đủ từng chặng (Classifier → Retrieval → Rerank → Prompt → LLM Generation), đo TTFT (Time To First Token), tổng latency, token usage và chi phí theo từng request; gắn user feedback.
  - **Automated LLM Evaluation**: xây dựng Golden Dataset kiểm thử; áp dụng **RAGAS / DeepEval** (Faithfulness, Answer Relevancy, Context Precision/Recall) và LLM-as-a-Judge; tích hợp **Eval Quality Gate** vào GitHub Actions để chặn PR làm tụt chất lượng RAG/Prompt.
  - **Guardrails & AI Security**: phát hiện & che giấu dữ liệu nhạy cảm (**PII redaction** như email, SĐT, API key) trước khi gửi ra LLM ngoài, phòng chống **Prompt Injection**, kiểm tra bám sát ngữ cảnh chống bịa thông tin (hallucination check).
  - **Self-hosted LLM Serving trên Cloud GPU (Lab ngắn hạn)**: hiểu cơ chế KV Cache, Continuous Batching, PagedAttention và định dạng weights từ Hugging Face (`safetensors` / `AWQ` / `GGUF`); thuê GPU Cloud trong vài giờ để triển khai **vLLM** (OpenAI-compatible server), dùng **Locust / k6** đo benchmark TTFT/TPOT/throughput dưới nhiều mức concurrency và kết nối tạm vào LiteLLM Gateway trước khi tắt máy GPU.
- **Công cụ trọng tâm**: `Langfuse`, `RAGAS` / `DeepEval`, `Presidio` / Guardrails framework, `vLLM` (lab GPU ngắn hạn), `Locust` / `k6`, `GitHub Actions`.
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Ra mắt **OpsDesk AI `v0.7`**: hoàn thiện vòng lặp Tracing → Evaluation Gate → Guardrails và có báo cáo benchmark thực nghiệm so sánh API vs self-hosted `vLLM`.
  - **Exit Criteria**: Chặn thành công một PR thay đổi prompt bị suy giảm điểm Faithfulness trong CI; Guardrails chặn/mask được mẫu PII và prompt injection test; lưu lại báo cáo benchmark `vLLM` đầy đủ trước khi hủy GPU instance.

---

### Giai đoạn 8 — Capstone Production Hardening, Chaos Drills & Portfolio
- **Thời lượng**: Tuần 33–36 (3–4 tuần)
- **Mục tiêu**: Tích hợp chặt chẽ toàn bộ kiến trúc thành một sản phẩm hoàn chỉnh, kiểm thử khả năng chịu lỗi thực tế và đóng gói hồ sơ kỹ thuật thuyết phục nhà tuyển dụng.
- **Kiến thức cần học**:
  - Rà soát kiến trúc End-to-End, bảo mật mạng/secrets/IAM và hiệu năng tổng thể.
  - Thực hành **Chaos & Recovery Drills**: diễn tập sập pod, lỗi deploy, hỏng model, sập LLM provider và khôi phục dữ liệu từ backup.
  - **FinOps cho AI Infrastructure**: tổng hợp bảng chi phí Cloud (AWS) + chi phí token LLM trên dashboard.
  - Kỹ năng tài liệu hóa kỹ sư hệ thống: viết **Architecture Decision Records (ADR)** (tại sao chọn kiến trúc này thay vì phương án khác), **Incident Runbooks**, vẽ sơ đồ kiến trúc và quay video demo hệ thống chạy thật.
- **Công cụ trọng tâm**: Toàn bộ stack đã học (đóng gói đồng bộ qua `Terraform`, `Helm`, `GitHub Actions`, `Grafana`, `Langfuse`, `MLflow`, `DVC`).
- **Sản phẩm & Tiêu chí hoàn thành**:
  - Phát hành **OpsDesk AI `v1.0`**: bản release hoàn chỉnh với Git tag `v1.0-production`, bộ test tự động, tài liệu ADR, Runbooks và video demo 5–10 phút.
  - **Exit Criteria**: Vượt qua toàn bộ 5 kịch bản kiểm thử Production & Chaos Drills mô tả trong [PROJECTS.md](./PROJECTS.md) và hoàn thiện README chuẩn portfolio để đưa vào CV.

---

## 4. Bản đồ Công nghệ (Tech Stack Matrix)

| Nhóm năng lực | Công nghệ trọng tâm | Mức độ mục tiêu |
| :--- | :--- | :--- |
| **Hệ điều hành & Scripting** | Ubuntu Linux, Bash, `Makefile`, Python (`uv`, `ruff`, `pytest`, `Alembic`) | Thành thạo vận hành, tự động hóa & chuẩn Python production |
| **Version Control & CI/CD** | Git, GitHub, GitHub Actions, GitHub OIDC, GHCR | Thành thạo thiết kế pipeline, xác thực an toàn & quality gate |
| **Container & Web Edge** | Docker, Docker Compose, Nginx, Let's Encrypt, Cloudflare (DNS, WAF, Tunnel, R2), Trivy | Thành thạo đóng gói & bảo vệ biên mạng chuẩn production |
| **Cloud & IaC** | AWS (IAM, VPC, S3, ECR, EC2, ALB, RDS, SSM, ECS, CloudWatch), Terraform | Vững kiến trúc lõi & viết Terraform modules |
| **Orchestration & Observability** | Kubernetes (`kind`/`k3s`, Helm, HPA, EKS demo), `Locust`/`k6`, Prometheus, Grafana, Loki | Thực chiến triển khai, scale, load-test & debug |
| **Classical MLOps** | Scikit-learn/LightGBM, `Hugging Face datasets`, DVC + S3, MLflow, Prefect, Evidently | Vững vòng đời dữ liệu, model & CT |
| **LLMOps & AI Infra** | FastAPI, pgvector/Qdrant, Hugging Face Hub, LiteLLM, Ollama, Langfuse, RAGAS/DeepEval, Guardrails, vLLM (lab) | Chuyên sâu kiến trúc hệ thống GenAI production |

### Danh sách Chưa học ngay (Defer List)
Để tránh dàn trải mất trọng tâm trong 8–9 tháng đầu, các công nghệ sau **chủ động gác lại** cho tới khi bạn đi làm hoặc mở rộng sau `v1.0`:
- Service Mesh (`Istio`, `Linkerd`) và các công cụ GitOps nâng cao quá sớm (`ArgoCD` đa cụm, `Flux`).
- Hạ tầng phân tán nặng (`Kubeflow`, `Ray`, `Apache Spark`, `KServe` chuyên sâu).
- Feature Store chuyên dụng (`Feast`, `Tecton`).
- Học song song nhiều Cloud (`GCP` và `Azure` cùng lúc với `AWS`), cũng như nền tảng Managed MLOps đóng gói sẵn (`GCP Vertex AI`, `AWS SageMaker`) trước khi nắm vững stack open-source — chỉ dùng **Gemini API** qua LiteLLM ở Giai đoạn 6–7.
- Edge Serverless trên Cloudflare (`Cloudflare Workers`, `Pages`, `D1`, `Durable Objects`) — chỉ tập trung vào lớp DNS/WAF/Tunnel/R2.
- Huấn luyện / pretraining hoặc fine-tuning LLM quy mô lớn (`DeepSpeed`, `Megatron-LM`, `RLHF`, `Hugging Face PEFT/TRL/Spaces`).
- Công cụ trùng lặp hoặc lệch trọng tâm lộ trình hiện tại: `Ansible` (ưu tiên immutable infra qua Docker/Terraform/K8s), `Jenkins`/`GitLab CI` (ưu tiên GitHub Actions), `Weights & Biases` (đã dùng MLflow + Langfuse), và dùng **Google Colab** làm môi trường dự án chính (chỉ dùng Colab nếu cần GPU miễn phí thử nghiệm nhanh ngoài dự án).

---

## 5. Nguyên tắc Kiểm soát Chi phí (Cost Guardrails)

| Nhóm chi phí | Quy tắc bắt buộc trong suốt lộ trình |
| :--- | :--- |
| **Tài khoản AWS** | Bật MFA ngay từ ngày đầu; tạo **AWS Budgets** cảnh báo ở các mốc **1 USD**, **5 USD** và **10 USD**/tháng. |
| **Dịch vụ tốn tiền theo giờ** | **Không bao giờ để chạy qua đêm** các tài nguyên tính phí cao như `Amazon EKS` (~73 USD/tháng riêng control plane), `NAT Gateway` (~32 USD/tháng), `RDS` cấu hình lớn hoặc `EC2 GPU`. Mọi bài lab AWS dựng bằng Terraform đều phải kết thúc phiên học bằng `terraform destroy`. |
| **Môi trường chạy 24/7 & Storage Lab** | Tận dụng **WSL2** trên máy cá nhân và **Ubuntu VPS** giá cố định (hoặc AWS Free Tier trong hạn mức miễn phí) cho dịch vụ bật thường xuyên; tận dụng **Cloudflare Free Tier** (DNS/WAF/Tunnel) và **Cloudflare R2** (0 USD egress) để giảm chi phí băng thông S3 cho dữ liệu lab. |
| **Chi phí LLM API** | Dùng **Ollama** (chạy local) và API free tier cho phát triển tính năng & unit test; cấu hình **LiteLLM budget cap** (giới hạn chi tiêu cứng theo ngày/tháng) khi gọi Gemini / OpenRouter / Bedrock. |
| **Cloud GPU Lab (Giai đoạn 7)** | Chỉ thuê GPU theo giờ cho các buổi benchmark `vLLM` có kịch bản chuẩn bị sẵn từ trước; chạy xong xuất log/số liệu và terminate instance ngay lập tức. |

---

## 6. Tài liệu chính thống chọn lọc theo 8 Giai đoạn

Ưu tiên đọc **Official Documentation** (ngắn, đúng phiên bản, cập nhật nhất) trước khi xem blog hay tutorial rời rạc:

| Giai đoạn | Nguồn tài liệu chính thống ưu tiên |
| :--- | :--- |
| **Giai đoạn 1** | [Ubuntu Server Docs](https://ubuntu.com/server/docs) · [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) · [Pro Git Book](https://git-scm.com/book/en/v2) |
| **Giai đoạn 2** | [Docker Docs](https://docs.docker.com/get-started/) · [uv Docs](https://docs.astral.sh/uv/) · [FastAPI Docs](https://fastapi.tiangolo.com/) · [Alembic Docs](https://alembic.sqlalchemy.org/en/latest/) · [GitHub Actions Docs](https://docs.github.com/en/actions) · [Nginx Docs](https://nginx.org/en/docs/) · [Cloudflare WAF/SSL Docs](https://developers.cloudflare.com/fundamentals/) |
| **Giai đoạn 3** | [AWS Well-Architected & Core Docs](https://docs.aws.amazon.com/) · [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials) · [GitHub OIDC with AWS](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) |
| **Giai đoạn 4** | [Kubernetes Docs](https://kubernetes.io/docs/home/) · [Helm Docs](https://helm.sh/docs/) · [Locust Docs](https://docs.locust.io/) · [Prometheus Docs](https://prometheus.io/docs/introduction/overview/) · [Grafana & Loki Docs](https://grafana.com/docs/) |
| **Giai đoạn 5** | [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) · [DVC Docs](https://dvc.org/doc) · [MLflow Docs](https://mlflow.org/docs/latest/) · [Prefect Docs](https://docs.prefect.io/) · [Evidently Docs](https://docs.evidentlyai.com/) |
| **Giai đoạn 6** | [pgvector Docs](https://github.com/pgvector/pgvector) / [Qdrant Docs](https://qdrant.tech/documentation/) · [Hugging Face Hub Docs](https://huggingface.co/docs/hub/index) · [LiteLLM Proxy Docs](https://docs.litellm.ai/docs/simple_proxy) · [Ollama Docs](https://github.com/ollama/ollama/tree/main/docs) · [Cloudflare R2 Docs](https://developers.cloudflare.com/r2/) |
| **Giai đoạn 7** | [Langfuse Docs](https://langfuse.com/docs) · [RAGAS Docs](https://docs.ragas.io/) / [DeepEval Docs](https://docs.confident-ai.com/) · [vLLM Docs](https://docs.vllm.ai/) |
| **Giai đoạn 8** | [ADR GitHub Guide](https://adr.github.io/) · [Google SRE Book (Incident & Postmortem)](https://sre.google/sre-book/table-of-contents/) |

---

## 7. Theo dõi tiến độ tổng thể (Master Progress Tracker)

> Khi chuẩn bị bước vào giai đoạn nào, bạn có thể yêu cầu thiết kế kế hoạch chi tiết theo từng tuần và danh sách bài tập cho giai đoạn đó (ví dụ lưu trong thư mục `phases/`).

- [ ] **Giai đoạn 1**: Linux Production, Networking & Automation (`linux-ops-lab`)
- [ ] **Giai đoạn 2**: Production Containers, CI/CD & HTTPS (`OpsDesk AI v0.1` → `v0.2`)
- [ ] **Giai đoạn 3**: AWS Cloud Core & Terraform IaC (`OpsDesk AI v0.3`)
- [ ] **Giai đoạn 4**: Kubernetes Thực chiến, EKS Demo & Observability (`OpsDesk AI v0.4`)
- [ ] **Giai đoạn 5**: Classical ML Engineering & MLOps Bridge (`OpsDesk AI v0.5`)
- [ ] **Giai đoạn 6**: GenAI / RAG Systems & LLM Gateway (`OpsDesk AI v0.6`)
- [ ] **Giai đoạn 7**: LLMOps Production: Eval, Tracing, Guardrails & vLLM Lab (`OpsDesk AI v0.7`)
- [ ] **Giai đoạn 8**: Capstone Production Hardening, Chaos Drills & Portfolio (`OpsDesk AI v1.0`)
