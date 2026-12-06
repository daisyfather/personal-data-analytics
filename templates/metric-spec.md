# Metric specification

Một metric có đúng một định nghĩa, có owner và có giới hạn được nói rõ. Định nghĩa nghiệp vụ (đặc biệt chỉ tiêu tài chính và theo quy định) thuộc Domain 01; file này khai báo cách tính và cách dùng trong Domain 06. Chỉ dùng ví dụ giả lập trong repo public.

- Metric ID / tên hiển thị:
- Business definition (tham chiếu nguồn định nghĩa, 01.04 / 01.05 nếu có):
- Quyết định mà metric phục vụ:
- Loại metric (simple, ratio, derived, cumulative, period-over-period):
- Công thức; numerator / denominator nếu là ratio:
- Measures và semantic model tham chiếu (xem [semantic-model-spec](semantic-model-spec.md)):
- Logical grain tính toán và các dimension được phép cắt:
- Aggregation: tính ở grain nào rồi mới tổng hợp; dimension semi-additive:
- Filter và phạm vi (sản phẩm, trạng thái, loại trừ):
- Time semantics: business date, as-of vs as-reported, calendar/fiscal, restatement:
- Currency và quy đổi:
- Nguồn đối soát chính thức và tolerance:
- Tests: giá trị kỳ vọng trên dữ liệu mẫu, regression check:
- Known limitations / cách hiểu sai thường gặp:
- Metric owner / business definition owner / technical owner:
- Version và lịch sử thay đổi (impact note khi đổi định nghĩa):
