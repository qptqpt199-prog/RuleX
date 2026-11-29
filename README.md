# RuleX

Tập quy tắc dùng cho các phiên làm việc với AI.

## Skill có sẵn

| Skill | Đường dẫn | Công dụng |
|---|---|---|
| token-thrift | `skills/token-thrift/SKILL.md` | Quy tắc ăn nói: không emoji, không icon, không sáo ngữ, giảm 40 đến 60 phần trăm token đệm |

## Cách dùng

Dán toàn bộ nội dung `SKILL.md` vào system prompt, phần custom instruction của trợ lý, hoặc file `CLAUDE.md` / `AGENTS.md` ở gốc dự án.
Với công cụ hỗ trợ skill theo thư mục, trỏ tới `skills/` là đủ.

## Cách thêm skill mới

Tạo thư mục `skills/<ten-skill>/` và file `SKILL.md` có frontmatter `name` và `description`, rồi thêm một dòng vào bảng trên.
