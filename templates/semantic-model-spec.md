# Semantic model specification

Khai báo logical grain và cách semantic layer trả lời câu hỏi. Stored grain, fact type và additivity thuộc fact specification (Domain 03, xem [fact-design](fact-design.md)); file này tham chiếu tới đó, không lặp lại. Chỉ dùng ví dụ giả lập trong repo public.

- Subject area / mục đích tiêu thụ:
- Người dùng và quyết định chính (tham chiếu 06.06.02 nếu có):
- Logical facts (mỗi logical fact):
  - Logical grain (một dòng logical đại diện cho ...):
  - Fact design tham chiếu (stored grain do 03 khai báo):
  - Logical table sources và content level của từng nguồn:
  - Quy tắc chọn nguồn / aggregate navigation, case không được trúng aggregate:
- Logical dimensions:
  - Hierarchy và level:
  - Role-playing / historical semantics (tham chiếu 03.04 nếu có):
- Relationships và join paths (cardinality, hướng, bridge, đường mơ hồ đã loại):
- Measures (mỗi measure): semantic aggregation rule, rule theo dimension (ví dụ LAST theo thời gian), level-based nếu có:
- Cross-subject / drill-across: dimension dùng chung, phạm vi conform, cách stitch:
- Presentation: tên, mô tả, folder, những gì cố ý không expose:
- Security: object-level, row-level, thuộc tính người dùng dùng để lọc:
- Semantic contract cho AI consumption (nếu có): metric và relationship được phép dùng, ràng buộc, golden questions:
- Tests: query mẫu + kết quả kỳ vọng, bẫy fan-out/chasm, security filter:
- Tách lớp kiến thức: phần nguyên lý chung / pattern / mapping công cụ (ví dụ Oracle Analytics):
- Limitations / alternatives / trade-offs:
- Semantic model owner / business definition owner:
