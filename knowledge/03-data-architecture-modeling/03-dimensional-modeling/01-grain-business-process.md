---
id: "03.03.01"
title: "Grain & Business Process"
parent: "03.03"
version: "0.1"
language: vi
prerequisites: ["03.02"]
related_topics: ["03.03.02", "03.03.04", "03.03.05", "04.02", "06.01"]
---
# Grain & Business Process

## Mục tiêu
Giải thích business process và grain; lựa chọn mức chi tiết, phát hiện fan-out, thiết kế grain-compatible facts/dimensions, kiểm soát aggregation và grain xuyên suốt pipeline. Liên kết với technical ownership của Data Mart, không mặc định Enterprise DWH ownership.

## Nguyên lý
Kimball four-step: chọn business process → declare grain → identify dimensions → identify facts. Business domain (tín dụng) không đồng nghĩa process (giải ngân, thu nợ, snapshot dư nợ). Report là cách tiêu thụ dữ liệu, không mặc định mỗi report cần một fact.

Grain là tuyên bố về ý nghĩa nghiệp vụ của một bản ghi, không phải primary key. Key/constraint hiện thực hóa và kiểm soát grain. Ví dụ: một lần giải ngân; một tài khoản vay tại cuối ngày; một hồ sơ tín dụng trong vòng đời. Grain nguồn và đích có thể khác nhau (account × component × date → account × date nếu chuẩn hóa phạm vi/đồng tiền). Cần xác định source system, currency, business date và phạm vi nếu chúng ảnh hưởng tính duy nhất.

## Fact types
| Kiểu | Grain giả lập | Lưu ý |
|---|---|---|
| Transaction | Một sự kiện giải ngân | Điều chỉnh/reversal theo nghiệp vụ |
| Periodic snapshot | Tài khoản × ngày nghiệp vụ | Balance semi-additive theo thời gian |
| Accumulating snapshot | Một hồ sơ với các mốc vòng đời | Update khi mốc thay đổi; định nghĩa reopening |
| Factless | Một sự kiện liên hệ khách hàng | Count theo grain; có thể mô hình coverage |

## Trade-offs
Atomic grain bảo toàn chiều phân tích và truy vết; aggregate thường giảm chi phí truy vấn, nhưng mất chiều chi tiết và có thêm chi phí refresh. Không mặc định phải giữ atomic ở mọi lớp nếu upstream đã có dữ liệu và đủ khả năng truy xuất. Xác định khả năng đối soát, retention, security, workload và SLA trước khi chọn.

## Aggregation
Flow (giải ngân) thường additive trong phạm vi và currency tương thích; stock (dư nợ) semi-additive. Năm số dư ngày 1000, 1100, 1200, 900, 800: cuối kỳ 800, bình quân 1000 nếu đủ ngày/trọng số bằng nhau; SUM 5000 không phải dư nợ cuối kỳ. NPL 10/1000 và 450/9000: tỷ lệ hợp nhất 460/10000 = 4,6%, không phải AVG(1%,5%) = 3%. Giữ tử/mẫu để tính ratio đúng grain.

## Fan-out và mixed grain
Một khoản vay có 2 giải ngân 60,40 và 3 thu nợ 10,20,5. JOIN theo loan_id tạo 6 dòng; SUM sai thành 300 và 70. Tổng hợp từng fact về cùng reporting grain rồi drill-across; không dùng SUM(DISTINCT amount) để che lỗi. Không trộn daily balance 500 lặp trên 3 transaction rows rồi SUM thành 1500. Tách fact và dùng conformed dimensions hoặc quy tắc allocation có kiểm chứng.

```sql
WITH d AS (
  SELECT loan_id, SUM(amount) AS disb_amount
  FROM fct_disbursement GROUP BY loan_id
), r AS (
  SELECT loan_id, SUM(amount) AS repay_amount
  FROM fct_repayment GROUP BY loan_id
)
SELECT COALESCE(d.loan_id,r.loan_id) AS loan_id,
       COALESCE(d.disb_amount,0) AS disb_amount,
       COALESCE(r.repay_amount,0) AS repay_amount
FROM d FULL OUTER JOIN r ON d.loan_id=r.loan_id;
```

Giả định toàn bộ dữ liệu đã lọc về cùng kỳ, phạm vi và đồng tiền, loan_id tương thích; không thay thế drill-across theo các dimension cụ thể khi cần phân tích đa chiều.

## Grain management xuyên pipeline
Source → working/staging → Data Mart → semantic layer → report. Kiểm tra cardinality khi JOIN, chuyển đổi grain có chủ đích, grain uniqueness/null keys, reconciliation, completeness, late data và backfill. Điều kiện MERGE phải phù hợp business key của grain, source và target không có duplicate tương ứng; uniqueness một mình không bảo đảm tính đúng đắn.

```sql
SELECT business_date, account_id, COUNT(*) AS row_count
FROM stg_loan_balance_daily
GROUP BY business_date, account_id
HAVING COUNT(*) > 1;
```

Giả định grain account × date. Nếu có currency/source system phân biệt account thì thêm khóa tương ứng. Semantic layer phải có logical grain, relationship, aggregation rule và time semantics đúng.

## Thiết kế chuẩn
Một fact specification nên có process, grain statement, business key, source grain, type, dimensions, measures, aggregation rules, load strategy, validation, limitations, technical owner và business definition owner. Xem [template](../../../templates/fact-design.md).

## Bài tập chưa có lời giải
Thiết kế mart tín dụng: khách hàng vay, giải ngân, thu nợ gốc/lãi, dư nợ cuối kỳ/bình quân, NPL, lead time hồ sơ, sản phẩm/chi nhánh/cán bộ. Nguồn có giao dịch, snapshot dư nợ, hồ sơ và lịch sử cán bộ. Nêu business processes, facts, grain, conformed dimensions, historical assignment, semi-additive measures, drill-across và kiểm thử. Giải thích trade-off, không cần viết SQL ban đầu.

## Tài liệu tham khảo
- [Kimball: Four-Step Dimensional Design Process](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/four-4-step-design-process/)
- [Kimball: Grain](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/)
- [Kimball: Dimensional Modeling Techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)

Bản seed tóm lược bài học đã trao đổi; ví dụ hoàn toàn giả lập. Chưa kiểm chứng nguồn web trong lần bootstrap. Tiến độ và assessment không nằm trong lesson.
