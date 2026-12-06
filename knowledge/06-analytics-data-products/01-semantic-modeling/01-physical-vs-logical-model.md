---
id: "06.01.01"
title: "Physical vs Logical Model"
parent: "06.01"
version: "0.1"
language: vi
prerequisites: []
recommended: ["03.03.01"]
related_topics: ["03.03.02", "03.05", "06.01.02", "06.01.03", "06.01.05", "06.01.07", "06.05.05"]
---
# Physical vs Logical Model

Topic đầu tiên của 06.01 Semantic Modeling. Không có Required prerequisite. [03.03.01 Grain & Business Process](../../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md) là Recommended; phần fact/dimension tối thiểu được giải thích ngay trong bài (03.03.02 chưa có lesson).

## Objectives

Sau topic này, người học:

1. Phân biệt được physical model (dữ liệu được lưu thế nào) với logical model (dữ liệu có nghĩa gì với nghiệp vụ).
2. Giải thích được semantic layer là một contract và một query generator, và vì sao view tổng hợp cố định chỉ làm được một phần của contract.
3. Xếp được các thành phần của một hệ thống báo cáo vào đúng lớp (physical / business model / presentation), và so sánh được với cách làm code-first.
4. Nhận diện được các failure mode của việc tách lớp và chọn được cách đặt semantics phù hợp với tình huống.

## Definition and core principles

### Bridging tối thiểu: fact và dimension

Fact chứa các đo lường của một business process ở một grain xác định (ví dụ dư nợ của một khế ước tại một ngày). Dimension chứa ngữ cảnh để cắt và lọc đo lường đó (ngày, khách hàng, sản phẩm, chi nhánh). Nội dung đầy đủ thuộc Domain 03 (03.03.01, 03.03.02).

### Physical vs logical

| | Physical model | Logical model |
|---|---|---|
| Trả lời | Dữ liệu được lưu ở đâu, thế nào | Dữ liệu có nghĩa gì với nghiệp vụ |
| Gồm | Bảng, cột, key, partition, aggregate table | Thực thể, measure, dimension, hierarchy, quy tắc cộng gộp, logical grain |
| Thay đổi khi | Đổi công nghệ, tối ưu hiệu năng, thêm nguồn | Đổi định nghĩa nghiệp vụ |

Nguyên lý: **tách logical khỏi physical để định nghĩa chỉ nằm một chỗ, còn grain của câu trả lời đi theo câu hỏi**. Tách lớp cho phép đổi cách lưu mà không đổi nghĩa, cho phép nhiều nguồn vật lý (chi tiết, aggregate) cùng phục vụ một đối tượng logical, và cho phép SQL được sinh theo từng câu hỏi.

### Contract và query generator

- **Contract**: semantic layer công bố một lời hứa: mỗi measure có đúng một nghĩa và một quy tắc cộng gộp; ai hỏi ở đâu cũng ra cùng một số. Người dùng thấy tên và mô tả, không thấy bảng.
- **Query generator**: SQL được sinh lúc người dùng hỏi. Cùng measure "dư nợ cuối kỳ" tháng 11, người kéo Vùng nhận `GROUP BY vung`, người kéo Sản phẩm × Nhóm nợ nhận `GROUP BY san_pham, nhom_no`; cả hai chỉ lấy ngày cuối kỳ.

View cố định chốt sẵn join, mức group by và filter ngay lúc viết. Một tầng view phân lớp (view nền ở grain chi tiết chứa toàn bộ quy tắc định nghĩa; view tổng hợp chỉ `SELECT` từ view nền) đạt được một nửa contract. Hai thứ view không làm được: sinh SQL theo câu hỏi, và gắn quy tắc cộng gộp vào measure. Một view chỉ là dữ liệu; `SUM(du_no)` qua 30 ngày vẫn chạy và ra số gấp 30 lần mà không có lỗi.

## Three knowledge layers

| Lớp | Nội dung trong topic này |
|---|---|
| Universal principle | Tách nghĩa khỏi cách lưu; định nghĩa ở một chỗ; SQL sinh theo câu hỏi; quy tắc cộng gộp thuộc về measure |
| Implementation patterns | Mô hình ba lớp trong BI tool; semantic model khai báo trên model transformation (code-first, headless); semantics trong mart dưới dạng view phân tầng |
| Technology mapping (Oracle Analytics, tham chiếu chính) | Physical layer; Business Model and Mapping layer (logical table, logical column, aggregation rule, Logical Table Source); Presentation layer (subject area). Direct database request / SQL viết tay đi vòng qua Business Model and Mapping layer |
| Technology mapping (dbt Semantic Layer, đối chiếu) | Semantic model gắn với một dbt model; entity (join key: primary, unique, foreign, natural), dimension (categorical, time), simple metric kèm `agg`; từ v1.12 simple metric thay cho measure; không có presentation layer riêng, BI tool gọi API và MetricFlow sinh SQL |

Theo tài liệu Oracle, tách Physical khỏi business model cho phép "federate multiple physical sources to the same logical object, enabling aggregate navigation and partitioning"; ở runtime, BI Server đánh giá Logical SQL trên business model rồi dùng mapping để chọn bảng vật lý phù hợp.

## Trade-offs and failure modes

### Failure modes

1. **Business model là bản sao của physical**: mỗi bảng thành một logical table, giữ tên kỹ thuật. Có ba lớp nhưng không có tách biệt.
2. **Logic chia ba nơi**: một phần trong view, một phần trong công thức business model, một phần trong SQL của analysis. Khi số lệch, không ai biết nguồn sự thật. Quy tắc: mỗi quy tắc định nghĩa sống ở đúng một tầng, và ghi lại tầng đó.
3. **Không khai báo logical grain**: hai fact khác grain (dư nợ khế ước × ngày, giải ngân theo giao dịch) gộp vào một logical fact gây fan-out.
4. **Lộ physical lên presentation**: nhiều cột ngày, tên cột kỹ thuật; người dùng chọn nhầm, số sai im lặng.
5. **Trừu tượng hóa quá tay**: SQL sinh ra tệ hoặc che vấn đề hiệu năng. Người thiết kế vẫn phải đọc được SQL được sinh.

### Chọn nơi đặt semantics

| | View + SQL trực tiếp | Semantic model trong BI tool | Headless semantic layer |
|---|---|---|---|
| Hợp khi | Báo cáo cố định, ít người dùng, cần giao nhanh | Nhiều người tự cắt số trong một BI tool | Nhiều tool (kể cả AI) dùng chung định nghĩa |
| Định nghĩa | Rải rác ở view và từng báo cáo | Một chỗ, gắn với BI tool | Một chỗ, version cùng code |
| Rủi ro chính | Definition sprawl, metric drift | Model lịch sử khó sửa | Thêm hệ thống phải vận hành |

Khóa cứng đầu ra (số tính sẵn ở grain cố định, người dùng dùng nguyên) là trade-off hợp lý cho báo cáo quản trị định kỳ: đổi linh hoạt lấy chắc chắn. Cái giá: mỗi câu hỏi mới cần một view mới; khi view không trả lời được, người dùng xuất Excel và tự cộng, đẩy lỗi ra ngoài tầm kiểm soát.

Với semantic model lịch sử cần tôn trọng, dùng cách thay dần (strangler): dựng business model hoặc subject area mới song song, chuyển từng metric, đối soát cũ và mới, rồi mới khai tử. Chi tiết ở 06.05.05.

## Synthetic banking example

Ngân hàng giả lập "NH Phương Nam" có `fct_du_no_khe_uoc_ngay` (một dòng = dư nợ của một khế ước nhận nợ tại một ngày nghiệp vụ) và `fct_giai_ngan` (một dòng = một giao dịch giải ngân). Cách làm chỉ có view tạo ra `v_du_no_chi_nhanh_thang`, `v_du_no_san_pham_thang`, `v_du_no_rm_ngay`..., mỗi view chứa một bản copy định nghĩa dư nợ (loại trạng thái đã tất toán, đã bán nợ, đã xử lý rủi ro; chỉ lấy gốc; quy đổi theo tỷ giá cuối ngày). Khi định nghĩa đổi, phải sửa và đối soát từng view.

Trong mô hình ba lớp: hai bảng fact, các bảng dimension và các view tổng hợp nằm ở physical; measure "dư nợ" (SUM theo các chiều thường, lấy giá trị ngày cuối theo thời gian) và các quy tắc định nghĩa nằm ở business model, các view tổng hợp được khai báo thành nguồn aggregate; subject area cho khối kinh doanh chỉ hiện một cột ngày nghiệp vụ và tên nghiệp vụ.

Lưu ý khi khai báo grain: dùng đúng tên thực thể nghiệp vụ (khế ước nhận nợ, không phải hợp đồng tín dụng hạn mức). "Các chiều khác cộng được" có ngoại lệ: dư nợ nguyên tệ chỉ cộng sau quy đổi; số khách hàng có dư nợ là distinct count (06.01.05).

## Practice and validation

Bài tập E1 (rút gọn cho 06.01.01), dùng case trên:

- a) Logical grain cho từng logical fact, mỗi fact một câu.
- b) Bốn quy tắc định nghĩa dư nợ (trạng thái, thành phần, tỷ giá, ngày chốt): đặt ở tầng nào (view, business model hay báo cáo), vì sao.
- c) Presentation cho khối kinh doanh: hiện gì, cố ý giấu gì.
- d) Bước đầu tiên chuyển một báo cáo dùng SQL trực tiếp sang business model mà không vỡ phần lịch sử.

Tiêu chí: grain dùng đúng thực thể nghiệp vụ; mỗi quy tắc nằm ở đúng một tầng và có lý do; không lộ chi tiết vật lý; bước chuyển đổi có đối soát và đường lùi. Thực hành hằng ngày: lời giải lưu dạng text trong version control, kèm ghi chú quyết định.

## References and limitations

- Oracle, [About Layers in the Oracle BI Repository](https://docs.oracle.com/en/middleware/bi/analytics-server/metadata-oas/layers-oracle-bi-repository.html) (Oracle Analytics Server). Đã đọc 2026-12-06.
- Oracle, [Plan the Logical Layer](https://docs.oracle.com/en/middleware/bi/analytics-server/datamodel-oas/plan-logical-layer.html) (Oracle Analytics Server, Semantic Modeler). Đã đọc 2026-12-06.
- dbt Labs, [Semantic models](https://docs.getdbt.com/docs/build/semantic-models) (áp dụng dbt v1.12 trở lên). Đã đọc 2026-12-06.
- Ralph Kimball, Margy Ross, *The Data Warehouse Toolkit*, 3rd ed.

Giới hạn: chi tiết Logical Table Source, content level và aggregate navigation chưa được kiểm chứng trong bài này, sẽ kiểm chứng khi viết 06.01.03. Cú pháp dbt Semantic Layer thay đổi theo phiên bản; kiểm tra lại trước khi dùng. Mọi ví dụ là giả lập.
