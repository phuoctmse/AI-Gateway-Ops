# PROJECT.md — AI Gateway Ops

## Mục tiêu
Portfolio project để apply vị trí DevOps Engineer, AI Transformation Team @ VNGGames.
Target: cover toàn bộ JD (infra core, CI/CD, AI platform ops, monitoring, security/compliance,
incident handling, cost control) + AI Fluency (chat/coding/agentic) + harness engineering pattern.

## Stack đã chốt (không brainstorm lại các mục này)
- Gateway: LiteLLM proxy, route Claude/OpenAI/+1 provider khác
- Observability: Langfuse + Prometheus/Grafana + OpenTelemetry
- Infra: Nginx, Redis, Postgres, Kafka (self-host trên K8s, không dùng managed MSK/DocumentDB)
- Orchestration: EKS, Helm chart per service
- CI/CD: GitLab CI
- IaC: Terraform
- Secrets: AWS Secrets Manager
- Agent: LangGraph, control loop theo Plan-Execute-Verify
- Chat interface: Slack bot/CLI nối vào gateway (ChatOps)

## Ràng buộc
- Ngân sách AWS tự trả — ưu tiên self-host thay vì managed service đắt
  (Kafka/MongoDB tự deploy trên EKS thay vì MSK/DocumentDB), có script tự động
  tắt cluster ngoài giờ demo/dùng
- Solo dev, dùng Claude Code hỗ trợ viết code nhưng cần hiểu sâu từng quyết định
  để trả lời được khi phỏng vấn

## Roadmap (5 phase)
1. Core gateway (LiteLLM + Nginx + Redis + Postgres, chạy Docker Compose local)
2. K8s + Helm + GitLab CI (deploy EKS)
3. Observability (Langfuse + Prometheus/Grafana + OTel) + audit log
4. Security (Secrets Manager) + Terraform IaC
5. Agent (LangGraph incident-triage) + ChatOps + cost dashboard

## Agent Design Patterns (áp dụng cho phase 5 — Incident-Triage Agent)
- Orchestrator-Workers: agent chính nhận alert, tự chia việc điều tra
  (query logs, query metrics, check runbook cũ) thành sub-task cho worker riêng
- Evaluator-Optimizer loop: sau khi draft postmortem, có bước riêng (evaluator)
  chấm draft theo tiêu chí (đủ root cause? có action item?) và lặp lại nếu chưa đạt
- Checkpoint guardrail: agent chỉ tạo PR draft/postmortem draft, KHÔNG được tự merge
  hoặc tự apply thay đổi hạ tầng — cần con người approve
- Progress tracking: dùng claude-progress.txt (xem CLAUDE.md) để agent/Claude Code
  giữ trạng thái công việc qua nhiều session

## AI Fluency (chứng minh trong docs/README, không chỉ code)
- Coding: CLAUDE.md + commit/PR ghi rõ phần AI generate vs. tự sửa và lý do
- Chat: ChatOps interface hỏi cost/log/status bằng ngôn ngữ tự nhiên
- Agentic: Incident-Triage Agent (Orchestrator-Workers + Evaluator-Optimizer)
