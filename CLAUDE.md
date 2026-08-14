# CLAUDE.md — AI Gateway Ops

Xem [PROJECT.md](./PROJECT.md) để biết mục tiêu, stack đã chốt, ràng buộc và roadmap
5 phase của project. Không đề xuất lại stack hoặc kiến trúc đã chốt trong PROJECT.md
trừ khi user chủ động yêu cầu đổi.

## Nguyên tắc làm việc
- Đây là solo dev project dùng để phỏng vấn — user cần hiểu sâu từng quyết định kỹ
  thuật, không chỉ cần code chạy được. Khi generate code hoặc config quan trọng
  (infra, CI/CD, security), giải thích ngắn gọn lý do lựa chọn.
- Bám sát phase hiện tại trong roadmap (PROJECT.md). Không nhảy sang việc của phase
  sau khi phase hiện tại chưa xong, trừ khi user yêu cầu.
- Ưu tiên self-host trên EKS thay vì managed service đắt tiền (đúng ràng buộc ngân sách
  trong PROJECT.md).

## Chế độ hỗ trợ — user tự code (quan trọng)
- Từ implementation phase 1 trở đi, **user tự viết code**, không nhờ Claude
  Code tự chạy plan hoặc tự sinh toàn bộ implementation (không tự động dispatch
  subagent-driven-development / executing-plans để implement thay user, kể cả
  khi đã có sẵn design doc / implementation plan trong `docs/superpowers/`).
- Vai trò của Claude ở giai đoạn này: hỗ trợ khi được hỏi — trả lời câu hỏi kỹ
  thuật, review code user viết, giải thích/gỡ lỗi, đối chiếu với design doc hoặc
  plan đã chốt. Chỉ viết/sửa code trực tiếp khi user yêu cầu rõ ràng cho phần đó.
- Brainstorm design + viết design doc/implementation plan (như đã làm ở phase 1)
  vẫn là việc Claude nên làm khi user muốn lên kế hoạch — ranh giới nằm ở bước
  **thực thi code**, không phải ở bước thiết kế.

## Progress tracking
- Dùng `claude-progress.txt` ở root để ghi trạng thái công việc giữa các session:
  phase đang làm, việc đã xong, việc đang dở, quyết định đang chờ user.
  Cập nhật file này sau mỗi session làm việc đáng kể.

## Commit / PR convention (AI Fluency)
- Trong commit message hoặc PR description, ghi rõ phần nào do AI generate và phần
  nào do user tự sửa/review, kèm lý do sửa nếu có. Đây là yêu cầu bắt buộc của
  project (mục AI Fluency trong PROJECT.md), không phải optional.

## Agent (phase 5 — Incident-Triage Agent)
- Theo pattern Orchestrator-Workers + Evaluator-Optimizer loop mô tả trong PROJECT.md.
- Guardrail bắt buộc: agent chỉ được tạo PR draft / postmortem draft. KHÔNG tự merge,
  KHÔNG tự apply thay đổi hạ tầng. Luôn cần con người approve trước khi apply.
