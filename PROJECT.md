# PROJECT.md — AI Gateway Ops

## Mục tiêu
Portfolio project để apply vị trí DevOps Engineer, AI Transformation Team @ VNGGames.
Target: cover toàn bộ JD (infra core, CI/CD, AI platform ops, monitoring, security/compliance,
incident handling, cost control) + AI Fluency (chat/coding/agentic) + harness engineering pattern.

## Stack đã chốt (không brainstorm lại các mục này)
- Gateway: LiteLLM proxy, route Claude/OpenAI/+1 provider khác
- Observability: Langfuse + Prometheus/Grafana + OpenTelemetry
- Infra: Nginx, Redis, Postgres, Kafka (self-host trên K8s, không dùng managed
  MSK/RDS/ElastiCache)
- Kafka use case (phase 3): gateway publish usage/audit event mỗi request qua
  callback LiteLLM → consumer audit-log writer (phase 3) + cost aggregator cho
  cost dashboard (phase 5); chọn Kafka vì log bền có retention/replay, nhiều
  consumer group độc lập, tách hot path request khỏi audit storage
- Orchestration: K8s local (kind/k3d — chọn khi vào phase 2) cho phase 1–5;
  EKS ở phase 6. Helm chart per service (dùng chung cho cả local và EKS)
- CI/CD: GitLab CI
- IaC: Terraform (phase 6, khi migrate lên AWS)
- AWS emulator (self-host, chạy trước khi lên AWS thật): Floci (chính — EKS
  chạy k3s thật, Lambda thực thi trong Docker, Secrets Manager rotation,
  EventBridge Scheduler) + AWS Emulator của AWS (phụ — đối chiếu API/fidelity)
- Secrets: secret store self-host ở phase 4 (tool chọn khi vào phase 4) →
  AWS Secrets Manager ở phase 6
- Agent: LangGraph, control loop theo Plan-Execute-Verify
- Chat interface: Slack bot/CLI nối vào gateway (ChatOps)
- Điểm cộng ngoài JD: Go K8s controller (`GatewayTeam` CRD, phase 2) — JD không
  yêu cầu Go, đây là lựa chọn chủ động để show kỹ năng rộng hơn JD

## Ràng buộc
- Ngân sách tự trả, chi phí vận hành căng — **ưu tiên self-host local**: phase 1–5
  chạy hoàn toàn trên máy local (Docker Compose → K8s local), chỉ migrate lên AWS
  ở phase 6 khi hệ thống gần hoàn thiện. Trên AWS vẫn self-host thay vì managed
  service đắt (Kafka/Postgres/Redis tự deploy trên EKS thay vì MSK/RDS/ElastiCache), có cơ chế
  tự động tắt/scale cluster ngoài giờ demo (chi tiết: xem phase 6)
- Tài nguyên máy local là giới hạn mới: Langfuse (kèm ClickHouse) + Kafka +
  Prometheus/Grafana cùng lúc khá nặng RAM — cần bật/tắt theo phase đang làm
- Solo dev, dùng Claude Code hỗ trợ viết code nhưng cần hiểu sâu từng quyết định
  để trả lời được khi phỏng vấn

## Roadmap (6 phase — phase 1–5 local, phase 6 lên AWS)
Chi tiết milestone/nghiệm thu từng phase: `docs/implementation-plan.md`.

1. Core gateway (LiteLLM + Nginx + Redis + Postgres, chạy Docker Compose local)
2. K8s local + Helm + GitLab CI (deploy vào cluster local). Milestone cuối,
   không bắt buộc (điểm cộng ngoài JD): thay `seed-keys.sh` (one-shot, phase 1)
   bằng `GatewayTeam` CRD + Go controller (`controller-runtime`), reconcile
   liên tục virtual key trong LiteLLM theo state khai báo trong K8s, deploy qua
   Helm chart. Quá tải thì lùi sau phase 5 — không phase nào phụ thuộc nó,
   trong lúc chờ `seed-keys.sh` vẫn dùng
3. Observability (Langfuse + Prometheus/Grafana + Alertmanager/alert rules + OTel)
   + audit log (schema + retention policy) + Kafka làm audit/usage event stream
   (gateway publish event, audit-log writer consume)
4. Security (secret store self-host + secret rotation runbook, image/dependency
   scanning [Trivy] thêm vào GitLab CI pipeline của phase 2, audit log access
   control/immutability)
5. Agent (LangGraph incident-triage, nhận trigger từ Alertmanager phase 3) +
   ChatOps + cost dashboard (dữ liệu từ cost aggregator consume Kafka, phase 3)
6. Migrate lên AWS: Terraform IaC (VPC, EKS, registry...), chuyển secret store
   sang AWS Secrets Manager, GitLab CI deploy lên EKS, cost-control (EventBridge
   + Lambda scale node group theo lịch — không dùng GitLab CI cron để tránh phải
   cấp AWS credentials dài hạn cho CI runner). Chia 2 bước:
   - 6a. Chạy toàn bộ trên emulator (Floci + AWS Emulator) — chi phí 0
   - 6b. Apply lên AWS thật trong thời gian ngắn để lấy bằng chứng thật, rồi destroy

### Ghi chú audit production-readiness (2026-08-21, cập nhật 2026-11-28)
Rà lại theo các mục JD (infra core, CI/CD, AI platform ops, monitoring,
security/compliance, incident handling, cost control) để gắn rõ các gap còn
thiếu vào đúng phase, tránh sót khi implement. Mapping dưới đây là bản hiện tại
(sau khi chuyển local-first — xem ghi chú bên dưới):
- Cost-control automation (tắt/scale cluster ngoài giờ) trước đây chỉ nằm ở
  mục Ràng buộc, chưa gắn phase nào — gắn vào phase 6 (cùng Terraform, Secrets
  Manager), dùng Terraform-managed EventBridge + Lambda thay vì scheduled
  pipeline trong GitLab CI.
- Security/compliance: secret rotation, image/dependency scanning, và audit log
  access control trước đây chưa được nhắc — gắn cả 3 vào phase 4, làm local
  (secret store self-host; pipeline cơ bản dựng ở phase 2, security gate siết
  sau ở phase 4, đúng thứ tự thực tế). Phase 6 chỉ chuyển secret store sang AWS
  Secrets Manager.
- Incident handling: agent phase 5 cần nguồn trigger — nay ghi rõ Alertmanager/
  alert rules thuộc phase 3, agent phase 5 tiêu thụ output của phase 3.
- Audit log retention (thời gian giữ) gắn vào phase 3 vì đó là nơi thiết kế
  schema/storage của audit log — tách với access control/immutability (phase 4)
  vì đây là hai mối quan tâm khác nhau (data lifecycle vs. quyền truy cập).

### Ghi chú chuyển sang local-first (2026-11-28)
- Lý do: chi phí vận hành AWS căng — EKS control plane, NAT Gateway, Load
  Balancer tính tiền cố định kể cả khi node group scale về 0. Phát triển local
  thì chi phí hạ tầng ≈ 0; AWS chỉ dùng khi hệ thống đã gần hoàn thiện.
- Hệ quả: Terraform, Secrets Manager, cost-control (EventBridge + Lambda) dời
  từ phase 4 sang phase 6; phase 4 giữ phần security làm được local.
- Yêu cầu thiết kế: những gì làm ở phase 2–5 (Helm chart, cách inject secret,
  CI pipeline) nên tách phần phụ thuộc môi trường ra values/config, để phase 6
  là "đổi môi trường" chứ không phải viết lại.
- Câu chuyện phỏng vấn: migrate local → cloud tự nó là bằng chứng cho mục
  cost control + khả năng tái tạo hạ tầng của JD.

### Ghi chú AWS emulator (2026-11-28)
- LocalStack loại: từ 03/2026 bắt buộc account + auth token, bản Community cũ
  không còn được cập nhật.
- Floci (MIT, không cần account/token, port 4566): phủ đủ nhu cầu phase 6 —
  EKS tạo k3s thật (kubectl/Helm dùng được), Lambda chạy Docker thật,
  RotateSecret qua Lambda, EventBridge Scheduler, Terraform.
- AWS Emulator (CC0, AWS phát hành 11/11/2026, HTTPS 127.0.0.1:9297, self-signed
  cert). Telemetry bật mặc định — tắt bằng `--telemetry off` / `EMULATOR_TELEMETRY=off`.
  Đánh giá ở commit 461e190 (27/11/2026), đọc code, CHƯA chạy thật (đây là bản
  ghi chính thức của kết luận):
  - Thư mục `issues/things-that-do-not-work/` KHÔNG đáng tin để kết luận: nhiều
    file đã cũ (vd `CreateSubnet` đã implement ở HEAD). Phải đọc header
    `IMPLEMENTED` trong `src/ops/<op>.rs`.
  - Toàn bộ API project cần (VPC, EKS, IAM, ECR, Secrets Manager/KMS, Scheduler,
    Lambda, Logs, S3/DynamoDB) đều đã implement → hợp làm nơi chạy Terraform.
  - Không làm được: EKS không chạy container image thật (K8s API giả lập);
    `docker push` vào ECR trả 405 (#250); STS không xác minh OIDC issuer ngoài
    như GitLab (#474); Lambda không gọi được EKS từ bên trong (không có `eks`
    trong bảng service của Lambda, chưa ai báo); state nằm trong RAM, restart
    là mất (#20); IAM evaluation không nhất quán (#419).
  - Terraform: pin AWS provider `< 6.23.0` (#56); module EKS cần truyền AMI tự
    chọn vì thiếu SSM parameter AMI của EKS (#535).
- Giới hạn chung: emulator ≠ kinh nghiệm production AWS (JD yêu cầu) → vẫn cần
  bước 6b trên AWS thật. EKS trên Floci là k3s nên VPC CNI/ALB/IAM khác AWS thật.

### Ghi chú `GatewayTeam` CRD (2026-08-23)

- Không phải feature bolt-on: `seed-keys.sh` (one-shot, hardcode 3 team) sẽ bất
  tiện ngay khi lên K8s ở phase 2 — thêm team mới phải sửa script + re-run job,
  không declarative. CRD + controller thay đúng chỗ này bằng cách khai báo team
  qua `kubectl apply`, controller tự đồng bộ virtual key trong LiteLLM.
- Vì sao không dùng Terraform hoặc giữ script đơn giản hơn: Terraform quản lý
  hạ tầng declarative nhưng không có reconcile loop liên tục; bài toán ở đây là
  đồng bộ liên tục 2 hệ thống (K8s state ↔ LiteLLM state) — đúng use-case của
  operator pattern, Terraform/script một lần không giải quyết được.
- Trade-off: thêm 1 hệ thống phải test (envtest/kind) — chấp nhận vì đây là
  điểm cộng chủ động ngoài JD (xem Stack), không phải yêu cầu bắt buộc.

## Agent Design Patterns (áp dụng cho phase 5 — Incident-Triage Agent)
- Orchestrator-Workers: agent chính nhận alert, tự chia việc điều tra
  (query logs, query metrics, check runbook cũ) thành sub-task cho worker riêng
- Evaluator-Optimizer loop: sau khi draft postmortem, có bước riêng (evaluator)
  chấm draft theo tiêu chí (đủ root cause? có action item?) và lặp lại nếu chưa đạt
- Checkpoint guardrail: agent chỉ tạo PR draft/postmortem draft, KHÔNG được tự merge
  hoặc tự apply thay đổi hạ tầng — cần con người approve
- State runtime của agent LangGraph: checkpointer (store chọn khi vào phase 5).
  Không lẫn với `claude-progress.txt` — file đó là harness pattern cho quy trình
  dev với Claude Code (giữ trạng thái qua nhiều session), không phải state của agent

## AI Fluency (chứng minh trong docs/README, không chỉ code)
- Coding: CLAUDE.md + commit/PR ghi rõ phần AI generate vs. tự sửa và lý do
- Chat: ChatOps interface hỏi cost/log/status bằng ngôn ngữ tự nhiên
- Agentic: Incident-Triage Agent (Orchestrator-Workers + Evaluator-Optimizer)

## Gap so với JD — chờ user quyết
- MySQL, MongoDB, ELK: JD có nhắc, chưa có trong stack.
- ISO 27001: chưa có tài liệu map control ↔ phần đã làm (secret, audit log,
  access control...).
- AWS: emulator (6a) + AWS thật ngắn hạn (6b) ≠ "production experience AWS".
