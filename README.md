# AI-ready Project Standard

Bộ tài liệu/template để chuẩn hóa repo cho AI-assisted development.

## Mục tiêu
- Giúp AI agent đọc code và làm việc có kỷ luật.
- Giảm overengineering, scope creep, và sửa lan.
- Ép AI nghĩ tới scale, DB, perf, và observability.
- Tạo bộ khung có thể copy sang repo khác.

## Nội dung
- `docs/ai-ready-project-standard.md`: tài liệu chuẩn đầy đủ.
- `templates/AGENTS.md`: contract làm việc cho AI agent.
- `templates/CLAUDE.md`: guardrails hành vi cho AI.
- `templates/docs/architecture/*`: template tài liệu kiến trúc.
- `templates/docs/workflows/*`: template workflow feature, bugfix, performance review.

## Cách dùng
1. Copy các file trong `templates/` sang repo đích.
2. Điền các placeholder theo stack thực tế.
3. Yêu cầu agent luôn đọc `AGENTS.md` trước khi code.
4. Đưa các rule vào CI / code review.
