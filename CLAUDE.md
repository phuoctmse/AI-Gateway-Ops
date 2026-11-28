# CLAUDE.md — AI Gateway Ops

Mục tiêu, stack đã chốt, ràng buộc, roadmap 6 phase: xem PROJECT.md (đọc khi task
đụng tới stack/kiến trúc/phase). Không đề xuất lại stack/kiến trúc đã chốt trừ khi
user yêu cầu; khi chọn tool mới, ưu tiên self-host chạy được local (phase 1–5 local,
phase 6 mới lên AWS/EKS — ngân sách tự trả, chi phí căng).

## Làm việc
- Bám phase hiện tại; không làm việc của phase sau trừ khi user yêu cầu.
- Plan: `docs/implementation-plan.md`, mức milestone cho mọi phase, không chứa
  code/config mẫu, để trống phần thiết kế; cập nhật khi chốt quyết định.
- Khi viết/đề xuất code hoặc config quan trọng (infra, CI/CD, security): giải thích
  ngắn lý do — user phải trả lời được khi phỏng vấn.
- `claude-progress.txt` (root): đọc đầu session; cập nhật sau session đáng kể
  (phase, đã xong, đang dở, quyết định chờ user).

## Ranh giới hỗ trợ — user tự code (cứng)
- User tự implement, tích hợp, gỡ lỗi môi trường thật, vận hành. Chỉ viết/sửa code
  khi user yêu cầu rõ cho phần đó. Không tự chạy plan / dispatch
  subagent-driven-development, executing-plans.
- KHÔNG viết trọn design doc / implementation plan để user gõ theo.
- NÊN: research, so sánh tool/pattern, nêu option + trade-off; giải thích, review,
  hỗ trợ debug khi được hỏi. User quyết định cuối.
- `docs/superpowers/` = "đáp án che" phase 1: không chủ động trích khi user đang nghĩ.

## Commit / PR
- Ghi rõ phần AI generate vs. phần user tự sửa/review (+ lý do sửa). Bắt buộc.
- KHÔNG thêm watermark Claude Code (`Co-Authored-By: Claude...`,
  `🤖 Generated with Claude Code`) vào commit message hoặc PR description.

## Guardrail
- Không tự merge PR, không tự apply thay đổi hạ tầng; Incident-Triage Agent (phase 5)
  cũng chỉ tạo PR/postmortem draft — con người approve trước khi apply.
