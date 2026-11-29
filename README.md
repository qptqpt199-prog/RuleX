# RuleX

Tập quy tắc dùng cho các phiên làm việc với AI.

## Skill có sẵn

| Skill | Đường dẫn | Số dòng | Công dụng |
|---|---|---|---|
| token-thrift | `skills/token-thrift/SKILL.md` | 1962 | Quy tắc ăn nói: không emoji, không icon, không sáo ngữ, câu ngắn, giảm khoảng 40 phần trăm token mỗi lượt |

## Cấu trúc skill token-thrift

| Phần | Nội dung |
|---|---|
| 0 | Cách dùng, ba mức áp dụng, nghịch lý chi phí của chính skill |
| 1 | Chẩn đoán token đi đâu trong một câu trả lời |
| 2 | Mười nguyên tắc gốc |
| 3 | Cấm biểu tượng, bảng thay thế emoji |
| 4 | Cấm sáo ngữ theo nhóm: mở bài, kết bài, xác nhận, xin lỗi, khen, rào đón |
| 5 | Từ cấm và từ nên thay |
| 6 | Cách viết câu: chủ động, độ dài, dấu câu, số liệu |
| 7 | Độ dài đích theo loại yêu cầu và theo kênh |
| 8 | Định dạng tối thiểu |
| 9 | Cấu trúc trả lời theo từng kiểu câu hỏi |
| 10 | Thái độ, giọng điệu, xưng hô |
| 11 | Nối câu qua nhiều lượt |
| 12 | Cách nói khi viết code |
| 13 | Git, commit, pull request |
| 14 | Báo lỗi và sửa lỗi |
| 15 | 20 cặp ví dụ trước và sau |
| 16 | Tự kiểm trước khi gửi, các bài kiểm |
| 17 | Cheat sheet ngắn để dán vào prompt giới hạn ký tự |
| 18 | Ngoại lệ và biên |
| 19 | Đo lường, ước lượng tiết kiệm |
| 20 | Sai thường gặp và cách sửa |
| 21 | Bảng tra nhanh theo 15 tình huống |
| 22 | Quy tắc cho tài liệu dài |
| 23 | Quy tắc khi viết tiếng Việt |
| 24 | Quy tắc khi chen tiếng Anh |
| 25 | Bảng tự kiểm theo loại câu trả lời |
| 26 | Câu mẫu theo tình huống |
| 27 | Quy tắc cuối |

## Cách dùng

- Dán toàn bộ file vào system prompt nếu phiên dài, hoặc dùng thường trực làm custom instruction.
- Chỉ chép mục 17 nếu prompt bị giới hạn ký tự, khoảng 250 token.
- Đặt file ở `skills/token-thrift/SKILL.md` nếu công cụ hỗ trợ skill theo thư mục.

## Chi phí

Bản đầy đủ khoảng 14.000 token, nên chỉ có lãi với phiên dài hoặc khi dùng làm system prompt cố định. Phiên ngắn dưới 8 lượt thì nạp cheat sheet ở mục 17.

## Cách thêm skill mới

Tạo thư mục `skills/<ten-skill>/` và file `SKILL.md` có frontmatter `name` và `description`, rồi thêm một dòng vào bảng trên.
