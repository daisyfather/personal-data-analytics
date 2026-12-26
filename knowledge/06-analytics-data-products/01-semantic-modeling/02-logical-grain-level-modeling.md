---
id: "06.01.02"
title: "Logical Grain & Level-based Modeling"
parent: "06.01"
version: "0.1"
language: vi
prerequisites: ["06.01.01"]
recommended: ["03.03.01"]
related_topics: ["03.03.01", "03.03.04", "03.03.05", "06.01.03", "06.01.04", "06.01.05"]
---
# Logical Grain & Level-based Modeling

Theo [knowledge mastery](../../../framework/knowledge-mastery.md), [banking context](../../../framework/banking-context.md) và [knowledge management](../../../framework/knowledge-management.md). Đây là Knowledge Note chuẩn của topic; không duy trì bản ghi chép trùng lặp ở nơi khác. Mọi ví dụ là giả lập; quy tắc nghiệp vụ là giả định minh họa.

> Trạng thái: đang soạn theo tiến độ học (v0.1). Các phần ghi "pending" sẽ được điền ở các bước tiếp theo của session.

## Learning objectives and prerequisites

Sau topic này người học:

1. Khai báo logical grain của một logical fact bằng ngôn ngữ nghiệp vụ và theo level của từng hierarchy.
2. Phân biệt logical grain với stored grain của từng nguồn; đọc và khai báo level of content.
3. Thiết kế hierarchy (level, level key, quan hệ nhiều-một) và nhận diện hierarchy không chặt.
4. Giải thích cách semantic layer dùng level để chọn nguồn và cộng gộp; nhận diện khi câu hỏi chi tiết hơn nguồn trả lời được.
5. Dùng level-based measure đúng chỗ (tỷ trọng, so với tổng) và biết rủi ro của nó.

Prerequisites. Required: [06.01.01 Physical vs Logical Model](01-physical-vs-logical-model.md). Recommended: [03.03.01 Grain & Business Process](../../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md) (stored/physical grain thuộc Domain 03). Related: 03.03.04 Conformed dimension, 03.03.05 Measure & Aggregation (chưa có lesson).

Ranh giới (theo [multi-agent collaboration](../../../framework/multi-agent-collaboration.md)): Domain 03 sở hữu stored fact grain; Domain 06 sở hữu logical grain, level of content và cách semantic layer chọn nguồn.

## Core concepts and definitions

Dữ liệu giả lập dùng xuyên topic:

`fct_loan_balance_daily` (một hợp đồng vay tại một ngày):

| contract | branch | region | product | date | balance |
|---|---|---|---|---|---|
| C01 | HN01 | Bắc | Vay nhà | 30/11 | 500 |
| C02 | HN01 | Bắc | Vay tiêu dùng | 30/11 | 300 |
| C03 | HN02 | Bắc | Vay nhà | 30/11 | 200 |
| C04 | HCM01 | Nam | Vay nhà | 30/11 | 400 |

`agg_balance_branch_month` (một chi nhánh tại cuối tháng): HN01 = 800, HN02 = 200, HCM01 = 400.

| Mã | Thuật ngữ | Định nghĩa dùng trong Domain 06 |
|---|---|---|
| D1 | Hierarchy | Chuỗi level có thứ tự, mỗi thành viên mức con thuộc đúng một thành viên mức cha (nhiều-một). Ví dụ: Ngày → Tháng → Quý → Năm; Chi nhánh → Vùng → Toàn hàng; Sản phẩm → Nhóm sản phẩm → Tất cả |
| D2 | Level, level key, Grand Total | Một mức trong hierarchy; level key định danh thành viên (branch_code); level trên cùng Grand Total có một thành viên duy nhất |
| D3 | Logical grain | Tổ hợp level (một level trên mỗi dimension) mà ở đó logical fact có nghĩa ở mức chi tiết nhất. Dư nợ: Hợp đồng × Ngày. Là cam kết với người dùng về mức chi tiết được phép hỏi |
| D4 | Stored grain | Grain của một nguồn vật lý cụ thể. Một logical fact có một logical grain nhưng có thể có nhiều nguồn với stored grain khác nhau (Hợp đồng × Ngày; Chi nhánh × Tháng) |
| D5 | Level of content (OAS) | Khai báo trên từng Logical Table Source: nguồn có dữ liệu ở level nào của từng hierarchy. Là stored grain viết bằng ngôn ngữ hierarchy |
| D6 | Level-based measure | Measure khóa ở một level cố định bất kể truy vấn kéo level nào (ví dụ dư nợ toàn vùng làm mẫu số tỷ trọng) |

Áp dụng: "dư nợ HN01 tháng 11" trả lời được từ cả hai nguồn (800). "Dư nợ hợp đồng C01" chỉ trả lời được từ nguồn chi tiết, vì level of content của aggregate thô hơn level được hỏi. Semantic layer phải biết điều này để chọn nguồn; người viết báo cáo không phải tự nhớ.

## Fundamental principles and design rules

Pending (bước 2: nền tảng lý thuyết, nguyên lý, design rule).

## Mechanisms, mental models and distinctions

Pending.

## Trade-offs, failure modes and anti-patterns

Pending.

## Worked synthetic Vietnamese banking case

Pending.

## Important insights and misconceptions

Pending.

## Practice and validation

Pending.

## Core Knowledge Requirements

Pending (đề xuất CKR khi hoàn thành phần cơ chế).

## Mastery and retention checks

Pending.

## Cross-topic connections, references and limitations

Pending.
