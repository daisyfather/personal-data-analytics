---
id: "06.01.01"
title: "Physical vs Logical Model"
parent: "06.01"
version: "0.3"
language: vi
prerequisites: []
recommended: ["03.03.01"]
related_topics: ["03.02", "03.03.02", "03.03.05", "03.05", "06.01.02", "06.01.03", "06.01.05", "06.01.07", "06.05.05"]
---
# Physical vs Logical Model

Theo [knowledge mastery](../../../framework/knowledge-mastery.md), [banking context](../../../framework/banking-context.md) và [knowledge management](../../../framework/knowledge-management.md). Đây là Knowledge Note chuẩn của topic; không duy trì bản ghi chép trùng lặp ở nơi khác. Topic mở đầu của 06.01 Semantic Modeling. Mọi ví dụ là giả lập; quy tắc nghiệp vụ trong case là giả định minh họa, không phải chính sách của ngân hàng cụ thể hay quy định pháp lý.

## Learning objectives and prerequisites

Sau topic này người học:

1. Phân biệt physical model và logical (semantic) model, và xếp một thay đổi vào đúng lớp kèm lý do.
2. Giải thích semantic layer là contract và query generator; chỉ ra phần nào view cố định làm được và phần nào không.
3. Lập luận về cách cộng gộp của measure từ bản chất đại lượng (stock, flow, value-per-unit).
4. Mô tả cơ chế query resolution và áp dụng design rule để tránh các anti-pattern.
5. Chọn nơi đặt semantics (bốn mức) cho một tình huống và giải thích trade-off.

Prerequisites. Required: không có. Recommended: [03.03.01 Grain & Business Process](../../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md). Related: 03.02 (nghĩa "logical model" trong ER), 03.03.02 Fact & Dimension (chưa có lesson; bridging tối thiểu bên dưới), 03.03.05 Measure & Aggregation (chưa có lesson).

Bridging fact/dimension: fact chứa đo lường của một business process ở một grain xác định; dimension chứa ngữ cảnh để cắt, lọc và nhóm đo lường đó.

## Core concepts and definitions

| Thuật ngữ | Định nghĩa dùng trong Domain 06 |
|---|---|
| Physical model | Cách dữ liệu được lưu: bảng, cột, kiểu, key, partition, index, aggregate table, vị trí (database/schema) |
| Logical (semantic) model | Nghĩa nghiệp vụ của dữ liệu, độc lập cách lưu: logical table, measure, dimension, hierarchy, relationship, logical grain, business rule, mapping |
| Semantic layer | Logical model + mapping sang physical + bộ máy sinh truy vấn (+ lớp trình bày) |
| Measure | Đại lượng đo được, luôn gắn với quy tắc cộng gộp |
| Dimension / attribute / hierarchy | Ngữ cảnh để cắt và lọc measure; hierarchy là chuỗi level có thứ tự (Vùng > Chi nhánh > PGD) |
| Logical grain | Một dòng logical của một logical fact đại diện cho gì, viết bằng ngôn ngữ nghiệp vụ |
| Business rule | Điều kiện quyết định cái gì được tính và tính thế nào (phạm vi, thành phần, tỷ giá, ngày chốt) |
| Query resolution | Quá trình biến một logical request thành physical SQL |

Phân biệt thuật ngữ: trong data modeling cổ điển, "logical data model" là tầng ER chuẩn hóa giữa conceptual và physical (thuộc 03.02). "Logical model" trong Domain 06 là mô hình nghiệp vụ phục vụ truy vấn phân tích. Cùng chữ, khác khái niệm.

## Fundamental principles and design rules

### Nền tảng lý thuyết

Các nguyên lý dưới đây không do công cụ BI đặt ra; chúng có gốc từ lý thuyết cơ sở dữ liệu và kỹ nghệ phần mềm:

- **Data independence** (Codd, 1970; kiến trúc ba schema ANSI/SPARC, 1975–1978). Ứng dụng không nên phụ thuộc vào cách lưu (physical data independence) và nên được che chắn khỏi thay đổi cấu trúc tổng thể (logical data independence). Ba schema external / conceptual / internal tương ứng gần đúng với presentation / business model / physical trong semantic layer. Semantic layer là áp dụng data independence cho tầng phân tích.
- **Information hiding** (Parnas, 1972). Chia module theo "quyết định thiết kế có khả năng thay đổi", mỗi module che giấu một quyết định. Cách lưu và nghĩa nghiệp vụ là hai quyết định thay đổi vì lý do khác nhau, nên phải tách.
- **Declarative query** (mô hình quan hệ). Người dùng nói muốn gì, hệ thống quyết định lấy thế nào. Semantic layer nâng mức khai báo từ "SQL trên bảng" lên "measure theo dimension".
- **Summarizability** (Lenz & Shoshani, 1997). Một phép tổng hợp chỉ đúng khi nhóm không giao nhau (disjointness), phủ đủ (completeness) và phép cộng tương thích với loại đại lượng (type compatibility): flow (lượng phát sinh trong kỳ), stock (trạng thái tại thời điểm), value-per-unit (giá, tỷ lệ, lãi suất). Stock không cộng theo thời gian; value-per-unit không cộng theo chiều nào. Kimball gọi tương ứng là additive / semi-additive / non-additive.

### Nguyên lý nền tảng (NP)

| ID | Nguyên lý | Hệ quả |
|---|---|---|
| NP1 | Tách theo lý do thay đổi: nghĩa và cách lưu đổi vì lý do khác nhau | Phép thử: thay đổi có làm số đổi không? Có → logical; không → physical |
| NP2 | Một nghĩa, một nguồn | Hai bản định nghĩa sẽ lệch nhau theo thời gian (metric drift) |
| NP3 | Khai báo nghĩa, suy ra truy vấn | Grain câu trả lời đi theo câu hỏi, không bị chốt khi viết view |
| NP4 | Tính cộng gộp là thuộc tính của đại lượng | Quy tắc cộng thuộc về measure, không thuộc về câu query |
| NP5 | Độc lập vị trí | Một đối tượng logical có thể được nhiều nguồn vật lý phục vụ (chi tiết, aggregate, partition, nhiều hệ thống) |

### Design rule (DR)

| ID | Rule | Từ |
|---|---|---|
| DR1 | Mỗi logical fact có đúng một logical grain, viết bằng thực thể nghiệp vụ chính xác (khế ước nhận nợ, không phải hợp đồng hạn mức) | NP3, NP4 |
| DR2 | Mỗi business rule sống ở đúng một tầng, tầng đó được ghi lại | NP2 |
| DR3 | Mỗi measure khai báo cách cộng theo từng dimension; stock không lấy SUM theo thời gian làm mặc định | NP4 |
| DR4 | Nghĩa khác nhau là measure khác nhau, tên khác nhau (số dư cuối kỳ ≠ số dư bình quân ≠ tích số dư) | NP2, NP4 |
| DR5 | Presentation chỉ hiện thứ có nghĩa nghiệp vụ; mỗi khái niệm một cột (một ngày nghiệp vụ) | NP1 |
| DR6 | Người thiết kế đọc được SQL được sinh; measure quan trọng có golden query | NP3, NP5 |

## Mechanisms, mental models and distinctions

### Contract và query generator

- Contract: semantic layer công bố một lời hứa: mỗi measure có một nghĩa, một quy tắc cộng; ai hỏi ở đâu cũng ra cùng số.
- Query generator: SQL được sinh lúc hỏi, theo cột người dùng chọn.

View cố định chốt join, mức group by và filter khi viết. View phân tầng (view nền chứa toàn bộ rule ở grain chi tiết, view tổng hợp chỉ đọc từ view nền) đạt một phần contract (NP2) nhưng không sinh truy vấn theo câu hỏi (NP3) và không gắn được quy tắc cộng vào measure (NP4): `SUM(so_du)` qua 30 ngày trên view nền vẫn chạy, không có lỗi.

### Query resolution: 8 bước

1. Nhận logical request: measure, attribute, filter (trong OAS là Logical SQL).
2. Xác định logical fact chứa measure.
3. Tìm join path trong logical model.
4. Xác định grain của câu trả lời từ các attribute được chọn.
5. Chọn nguồn vật lý đủ chi tiết cho grain đó (aggregate navigation, xem 06.01.03).
6. Ghép business rule, filter người dùng, security filter.
7. Áp quy tắc cộng theo từng dimension.
8. Sinh physical SQL, đẩy xuống database, trả kết quả (có thể cache).

Truy vấn SQL viết tay trực tiếp (direct query) bỏ qua bước 2–7: người viết tự làm, mỗi báo cáo một lần.

### Hành vi cộng gộp theo loại đại lượng

| Loại | Ví dụ ngân hàng | Theo các chiều thường | Theo thời gian |
|---|---|---|---|
| Flow | Doanh số giải ngân, tiền nộp, phí thu | SUM | SUM |
| Stock | Dư nợ, số dư tiền gửi, hạn mức còn lại | SUM (sau quy đổi cùng đơn vị) | LAST (cuối kỳ) hoặc AVG có trọng số (bình quân); SUM chỉ là tích số dư |
| Value-per-unit | Lãi suất, tỷ giá, tỷ lệ NPL | Không cộng; tính lại từ tử/mẫu | Không cộng |

## Trade-offs, failure modes and anti-patterns

### Bốn mức đặt semantics

| Mức | Cách làm | Phù hợp | Rủi ro chính |
|---|---|---|---|
| 0 | SQL riêng trong từng báo cáo | Báo cáo một lần, thử nghiệm | Mỗi báo cáo một định nghĩa |
| 1 | View phân tầng trong mart | Ít báo cáo, cố định, cần nhanh | Definition sprawl khi câu hỏi tăng |
| 2 | Semantic model trong BI tool | Nhiều người tự cắt số trong một công cụ | Model lịch sử khó sửa, phụ thuộc công cụ |
| 3 | Headless semantic layer | Nhiều công cụ và AI dùng chung định nghĩa | Thêm hệ thống phải vận hành |

Năm câu hỏi quyết định: số báo cáo dùng chung measure; tần suất câu hỏi mới; tốc độ đổi định nghĩa; số nguồn vật lý cho một đối tượng logical; năng lực làm chủ model. Khóa cứng đầu ra (số tính sẵn ở grain cố định) là trade-off hợp lý cho báo cáo định kỳ: đổi linh hoạt lấy chắc chắn; cái giá là view tăng theo số câu hỏi và người dùng tự cộng lại ngoài hệ thống.

### Anti-pattern

| Anti-pattern | Biểu hiện | Vi phạm | Phát hiện |
|---|---|---|---|
| Trộn grain trong một logical fact | Fan-out, số nhân bản | DR1 | Grain test, golden query |
| Stock SUM theo thời gian | Số dư quý gấp ~90 lần | DR3 | Golden query |
| Logic chia nhiều tầng | Hai báo cáo cùng tên ra hai số | DR2 | Đối soát hai đường, danh mục rule |
| Rule mơ hồ (tỷ giá ngày nào) | Số kỳ đã đóng tự đổi | DR2 | Chạy lại kỳ đã đóng |
| Lộ cột kỹ thuật | Lọc nhầm ngày ETL | DR5 | Review presentation |
| Logical là bản sao physical | Người dùng vẫn phải biết join | NP1 | Review model |
| Không ai đọc SQL được sinh | Chậm, không trúng aggregate | DR6 | Đọc query log |

Thay semantic model lịch sử: thay dần (strangler): dựng song song, chuyển từng measure, đối soát, rồi khai tử (06.05.05).

## Worked synthetic Vietnamese banking case

### Case chính: tiền gửi CASA

Câu hỏi nghiệp vụ: "Số dư CASA theo vùng, quý 4" và "Tiền nộp theo vùng, quý 4".

Embedded Business Learning: CASA (tiền gửi không kỳ hạn: tài khoản thanh toán, tiết kiệm không kỳ hạn) là nguồn vốn chi phí thấp, nên ngân hàng theo dõi CASA ratio (CASA / tổng huy động) vì nó ảnh hưởng chi phí vốn và NIM. Vòng đời: mở tài khoản → nộp/rút/chuyển → tính lãi không kỳ hạn → phong tỏa/đóng. Loại tài khoản nào thuộc CASA (ví dụ ký quỹ) là chính sách riêng từng ngân hàng; ở đây là giả định minh họa. Dữ liệu sinh ra: số dư cuối ngày (stock) và giao dịch (flow). Liên kết Domain 01: 01.02, 01.03, 01.04.

Physical:

```
fct_so_du_tk_ngay (tai_khoan_id, ngay, so_du_quy_doi)
fct_gd_tien_gui   (gd_id, tai_khoan_id, ngay, loai_gd, so_tien_quy_doi, trang_thai)
dim_tai_khoan     (tai_khoan_id, loai_tk, chi_nhanh_id)
dim_chi_nhanh     (chi_nhanh_id, ten_chi_nhanh, vung)
```

Logical: "Số dư CASA" (grain: một tài khoản × một ngày; rule loại tài khoản; LAST theo thời gian, SUM chiều khác). "Tiền nộp" (grain: một giao dịch; rule `loai_gd = 'nộp'` và loại giao dịch hủy; SUM mọi chiều).

SQL được sinh cho "Số dư CASA theo vùng, quý 4":

```sql
SELECT c.vung, SUM(f.so_du_quy_doi) AS so_du_casa
FROM fct_so_du_tk_ngay f
JOIN dim_tai_khoan t ON t.tai_khoan_id = f.tai_khoan_id
JOIN dim_chi_nhanh c ON c.chi_nhanh_id = t.chi_nhanh_id
WHERE t.loai_tk IN ('thanh toán','tiết kiệm KKH')
  AND f.ngay = DATE '2026-12-31'
GROUP BY c.vung;
```

Với "Tiền nộp" chỉ bước 7 khác: SUM cả khoảng `2026-10-01`–`2026-12-31`. Cùng hình thức câu hỏi, khác SQL, vì quy tắc cộng nằm ở measure.

Kiểm tra: golden query trên dữ liệu mẫu; không measure nào thuộc loại stock có SUM theo thời gian; số dư cuối quý khớp với báo cáo huy động đã chốt.

### Case đối chiếu: dư nợ cho vay đa tiền tệ

Dữ liệu mẫu (đơn vị giả lập), tỷ giá USD ngày 30/11 = 25:

| Khế ước | Vùng | Ngày | Tiền | Dư nợ gốc nguyên tệ | Trạng thái |
|---|---|---|---|---|---|
| KU1 | HCM | 29/11, 30/11 | VND | 1000, 1000 | hoạt động |
| KU2 | HCM | 29/11, 30/11 | USD | 20, 20 | hoạt động |
| KU3 | HCM | 29/11, 30/11 | VND | 500, 0 | 30/11 đã tất toán |

"Dư nợ vùng HCM tháng 11": SUM thẳng ra 2540 (cộng hai ngày, trộn tiền tệ); chỉ lấy 30/11 ra 1020 (chưa quy đổi); đúng là 1500. Bốn quyết định (ngày chốt, tỷ giá, trạng thái, thành phần) không nằm trong physical model; logical model ghi chúng thành rule một lần. EBL: dư nợ là stock ở mức khế ước nhận nợ; một hợp đồng hạn mức có thể có nhiều khế ước; liên kết 01.03, 01.04, 01.05.

### Ba cách hiện thực cùng bài toán

| | View phân tầng | OAS (RPD / Semantic Modeler) | dbt Semantic Layer |
|---|---|---|---|
| Rule phạm vi | Trong view nền | Điều kiện của Logical Table Source | Trong model transformation |
| Công thức quy đổi | Cột trong view nền | Logical column | Cột trong model |
| "Cuối kỳ" | Viết lại trong từng view tổng hợp | Aggregation rule theo dimension (LAST theo time dimension có chronological key) | `non_additive_dimension` trên simple metric |
| Cắt thêm chiều mới | View mới | Thêm dimension | Thêm dimension |
| Người dùng | Ai đọc view | Trong OAS | Mọi công cụ qua API |

Lớp công cụ là Reference/Should Know; nguyên lý ở trên không đổi giữa ba cách.

## Important insights and misconceptions

Chắt lọc từ các buổi học 2026-12-06 đến 2026-12-09 (chỉ giữ phần tổng quát, không có thông tin cá nhân).

| # | Nhầm lẫn hay gặp | Hiểu đúng |
|---|---|---|
| 1 | "View đã ẩn bảng gốc nên view là semantic layer" | View phân tầng chỉ đạt nửa contract (một nguồn định nghĩa). Nó không sinh truy vấn theo câu hỏi và không gắn quy tắc cộng vào measure. |
| 2 | "Cộng số dư theo thời gian không sai, chỉ vô nghĩa" | Tổng số dư qua các ngày là tích số dư (balance-days), có nghĩa riêng: tử số của số dư bình quân và nền tính lãi. Lỗi nằm ở việc gắn nhãn nó là "số dư". Mỗi nghĩa là một measure riêng (DR4). |
| 3 | "Grain là hợp đồng × ngày" | Grain phải dùng đúng thực thể nghiệp vụ. Hợp đồng hạn mức có thể có nhiều khế ước nhận nợ; dư nợ phát sinh ở mức khế ước. Gọi sai tên thực thể dẫn tới join sai và fan-out. |
| 4 | "Stock cộng được theo mọi chiều trừ thời gian" | Còn hai ngoại lệ: số tiền nguyên tệ chỉ cộng sau quy đổi cùng đơn vị (tỷ giá của ngày nào phải được chốt); đếm khách hàng là distinct count, vi phạm disjointness khi một khách thuộc nhiều nhóm. |
| 5 | "Có BI tool có semantic layer thì báo cáo đã dùng semantic layer" | SQL viết tay trực tiếp (direct query) bỏ qua bước 2–7 của query resolution. Mỗi báo cáo như vậy là một bản định nghĩa mới. |
| 6 | "Khóa cứng đầu ra là cách làm sai" | Là trade-off hợp lý cho báo cáo định kỳ (đổi linh hoạt lấy chắc chắn). Cái giá: số view tăng theo số câu hỏi; người dùng tự cộng lại ngoài hệ thống, đẩy lỗi ra chỗ không kiểm soát được. |
| 7 | "Hai báo cáo lệch là do định nghĩa nằm hai nơi" | Đó là giả thuyết hàng đầu, chưa phải kết luận. Loại trừ trước: ngày chốt khác, tỷ giá khác, phạm vi khác, cache cũ. Sửa bền vững: một tầng cho rule, báo cáo không đọc bảng gốc chưa áp rule, golden query đối soát. |
| 8 | "Logical model là tầng ER chuẩn hóa" | Đó là nghĩa của 03.02. Trong Domain 06, logical model là mô hình nghiệp vụ phục vụ truy vấn phân tích. |
| 9 | "Thay đổi nào cũng là thay đổi model" | Phép thử NP1: thay đổi có làm số đổi không? Có là logical; không là physical (partition, aggregate, index). |
| 10 | "Model lịch sử khó sửa thì giữ nguyên hoặc làm lại toàn bộ" | Thay dần (strangler): dựng song song, chuyển từng measure, đối soát, rồi khai tử. |
| 11 | "Grain nên viết theo góc nhìn khách hàng: một lần quẹt thẻ là một thanh toán" | Tách grain declaration (cho người thiết kế, chính xác về sự kiện dữ liệu ghi lại) khỏi presentation label (cho người dùng, dễ hiểu). Với khách, authorization, clearing, posting đều là "thanh toán"; dữ liệu ghi theo góc nhìn ngân hàng, và một lần quẹt có thể sinh nhiều yêu cầu phê duyệt (từ chối rồi quẹt lại, incremental authorization). |
| 12 | "Đúng loại đại lượng thì cộng đúng" | Measure còn có thực thể sở hữu (owner entity). Hạn mức thuộc tài khoản thẻ, không thuộc thẻ; lưu ở grain mịn hơn thực thể sở hữu thì giá trị lặp và SUM phồng (vi phạm disjointness). Quy tắc loại này do nghiệp vụ quyết định, không suy ra từ kiểu dữ liệu: phải hỏi và ghi vào spec. |
| 13 | "Không rành nghiệp vụ thì không xác định được thực thể sở hữu" | Hỏi theo thứ tự: con số là thuộc tính của cái gì (chứng từ ghi tên ai); phép thử nhân đôi (thêm một dòng con, con số có đổi không); ai quyết định và thay đổi nó; kiểm bằng dữ liệu (`COUNT(DISTINCT value)` theo thực thể cha); đối soát với số chính thức; hỏi nghiệp vụ bằng câu đóng về hệ quả khi cộng. |
| 14 | "Định nghĩa ra đúng số là định nghĩa tốt" | Một định nghĩa xuất phát từ sự kiện sai (authorization) rồi trừ dần ngoại lệ vẫn là thiết kế tồi: ngoại lệ chưa lường trước sẽ làm sai số. Định nghĩa chuẩn xuất phát từ sự kiện đúng (bút toán đã ghi nhận). |
| 15 | "Định nghĩa metric có thể nhắc tên bảng, tên cột" | Hai tầng: định nghĩa nghiệp vụ (ngôn ngữ nghiệp vụ, không tên bảng) và đặc tả semantic (logical fact, measure, rule); tên physical chỉ xuất hiện ở phần mapping. |
| 16 | "Logical table và physical table luôn 1-1" | Bốn kiểu quan hệ: 1–1; 1 logical – nhiều physical (chi tiết + aggregate, tách năm, hiện tại/lịch sử); nhiều logical – 1 physical (role-playing date, một bảng chứa nhiều loại sự kiện); nhiều–nhiều. 1-1 là tự nhiên khi mart đã dimensional, chỉ thành anti-pattern khi logical không thêm tên nghiệp vụ, rule, hierarchy hay khả năng đổi nguồn. Phép thử: đổi bảng vật lý thì logical có giữ nguyên không? Đặt tên hai không gian khác nhau và ghi kèm mapping. |
| 17 | "Thêm bảng aggregate là thay đổi logical vì phải khai báo lên logical layer" | Phép thử NP1: số không đổi nên là physical; logical table và measure giữ nguyên, chỉ mapping thêm một nguồn. Rủi ro: aggregate tự áp lại rule theo cách riêng sẽ thành định nghĩa thứ hai (DR2); phải dựng từ định nghĩa đã khai báo và có golden query đối soát hai đường. |
| 18 | "Mỗi khối một định nghĩa (bounded context) là đủ" | Đúng trong từng khối, nhưng semantic layer phục vụ toàn ngân hàng: hai measure phải có tên khác nhau ở presentation (theo ngày giao dịch / ghi nhận), glossary ghi quan hệ và đối soát (context map), và một số chính thức cho KPI cấp ngân hàng có người sở hữu (07.01). |
| 19 | "Có AI thì chọn mức cao nhất (headless)" | Mức đặt semantics chọn bằng năm câu hỏi, không chọn theo mức. Headless chỉ giải quyết nhất quán nếu nó là nguồn định nghĩa duy nhất; giữ measure ở cả RPD và headless layer là quay lại definition sprawl ở tầng cao hơn. Lộ trình theo giai đoạn (mức 2 rồi 3) thường thực tế hơn khi AI chưa chắc chắn. |
| 20 | "Phải sửa ở BMM nên là thay đổi logical" | Phân biệt tầng phải chạm vào với bản chất thay đổi. Thêm một Logical Table Source (ví dụ bảng aggregate) được khai báo ở BMM nhưng chỉ nói dữ liệu lấy ở đâu; grain logical và nghĩa của measure không đổi, nên là thay đổi physical. Phép thử: đọc từ nguồn mới và nguồn cũ phải ra cùng một số. |
| 21 | "Cách tính, loại trừ, chiều cộng là việc của query generator" | Đó là nội dung đã khai báo trong contract. Query generator chỉ quyết định cách thực thi: chọn LTS, đường join, GROUP BY, dialect, push-down. Quy tắc nối M1 với M2: đổi mà số đổi thì thuộc contract; đổi mà số không đổi thì thuộc generator. Ví dụ trong case chuyển tiền quốc tế: chọn ngày giá trị hay ngày lập lệnh và thời điểm loại lệnh bị trả về là contract. |

## Practice and validation

Bài tập độc lập (bối cảnh thẻ tín dụng, khác case đã giải). EBL tối thiểu: giao dịch thẻ đi qua authorization (giữ hạn mức), clearing (thông tin tài chính), posting (ghi nhận vào dư nợ thẻ), có thể có reversal/refund; trình tự cụ thể phụ thuộc tổ chức thẻ và ngân hàng (minh họa, liên kết 01.02, 01.03, 01.05).

Physical giả lập: `fct_authorization`, `fct_posting`, `fct_so_du_the_ngay`, `dim_the`, `dim_merchant`, `dim_ngay`.

1. Viết logical grain cho từng logical fact.
2. Phân loại measure: doanh số giao dịch đã posting, số tiền authorization, dư nợ thẻ cuối ngày, hạn mức khả dụng, tỷ lệ sử dụng hạn mức; cho biết flow / stock / value-per-unit và cách cộng theo thời gian.
3. Nêu business rule nào phải nằm ở đúng một tầng và tầng nào.
4. Chẩn đoán: báo cáo A "doanh số thẻ tháng 11" lớn hơn báo cáo B 4%. A đọc authorization, B đọc posting. Giải thích và đề xuất định nghĩa chuẩn.
5. Chọn mức đặt semantics (0–3) cho một ngân hàng muốn cả dashboard OAS và chatbot hỏi số; nêu lý do.

Lời giải mẫu không công bố cùng bài tập để giữ tính độc lập của kiểm tra.

## Core Knowledge Requirements

| ID | Requirement | Tier | Observable check |
|---|---|---|---|
| M1 | Phân biệt physical và logical; xếp thay đổi vào đúng lớp kèm lý do | Must Master | Phân loại các thay đổi ở case mới, giải thích bằng NP1 |
| M2 | Semantic layer là contract và query generator; view cố định chỉ đạt một phần | Must Master | Giải thích không gợi ý trên sản phẩm khác |
| M3 | Cách cộng là thuộc tính của đại lượng (flow/stock/value-per-unit) | Must Master | Phân loại measure mới và nêu sai số khi cộng sai |
| M4 | Mỗi rule một tầng; chẩn đoán số lệch do logic chia tầng | Must Master | Error diagnosis: liệt kê giả thuyết, cách xác minh, cách sửa bền vững |
| U1 | Thành phần logical model; logical grain bằng ngôn ngữ nghiệp vụ | Must Understand | Viết grain cho fact mới |
| U2 | Query resolution 8 bước | Must Understand | Mô tả các bước cho query mẫu |
| U3 | Bốn mức và năm câu hỏi quyết định | Must Understand | Chọn mức cho tình huống, có trade-off |
| U4 | Anti-pattern và kiểm tra tương ứng | Must Understand | Ghép lỗi với design rule và kiểm tra |
| U5 | Ánh xạ OAS Physical / BMM / Presentation; direct query bỏ qua BMM | Must Understand | Xếp thành phần vào đúng lớp |
| S1 | Nền tảng lý thuyết (data independence, information hiding, summarizability); khái niệm dbt Semantic Layer; hai nghĩa "logical model" | Should Know | Nhận ra và nêu nguồn |
| R1 | Cú pháp YAML, màn hình cấu hình RPD | Reference Knowledge | Tra cứu đúng khi cần |

## Mastery and retention checks

Câu hỏi truy hồi không xem tài liệu (đổi bối cảnh mỗi lần):

- Một thay đổi bất kỳ (đổi partition, đổi định nghĩa, thêm aggregate, đổi tỷ giá quy đổi): thuộc lớp nào, vì sao?
- Vì sao view phân tầng không thay thế được semantic layer hoàn toàn? Nêu hai điều view không làm được.
- Cho ba measure ở một sản phẩm mới: loại đại lượng và cách cộng theo thời gian.
- Hai báo cáo cùng tên lệch số: các giả thuyết, thứ tự kiểm tra, cách sửa để không lặp lại.

Lịch mặc định cho Must Master: khoảng +1, +7, +30, +90 ngày sau khi đạt kiểm tra độc lập. Kết quả cá nhân lưu ở kho riêng, không lưu trong repo.

## Review questions and linked artifacts

Câu hỏi truy hồi nằm ở mục "Mastery and retention checks". Case chính (CASA), case đối chiếu (dư nợ đa tiền tệ) và bài tập độc lập (thẻ tín dụng) nằm ngay trong note này; chưa cần file case riêng. Review sheet và mindmap của nhóm 06.01 sẽ tạo khi hợp nhất nhóm (chưa tạo).

## Cross-topic connections, references and limitations

Kết nối: 03.03.01 (grain, fan-out), 03.03.05 (additivity, canonical), 06.01.02 (logical grain và level), 06.01.03 (aggregate navigation, bước 5), 06.01.05 (semantic aggregation, mở rộng M3), 06.01.07 (kiến trúc semantic), 06.05.05 (thay đổi và khai tử).

Tham khảo:

- E. F. Codd, "A Relational Model of Data for Large Shared Data Banks", *Communications of the ACM*, 1970 (data independence).
- ANSI/X3/SPARC Study Group on DBMS, Interim Report (1975) và báo cáo cuối (Tsichritzis & Klug, 1978) (kiến trúc ba schema).
- D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", *Communications of the ACM*, 1972.
- H.-J. Lenz, A. Shoshani, "Summarizability in OLAP and Statistical Data Bases", SSDBM 1997.
- R. Kimball, M. Ross, *The Data Warehouse Toolkit*, 3rd ed. (additive, semi-additive, non-additive facts).
- Oracle, [About Layers in the Oracle BI Repository](https://docs.oracle.com/en/middleware/bi/analytics-server/metadata-oas/layers-oracle-bi-repository.html), [Plan the Logical Layer](https://docs.oracle.com/en/middleware/bi/analytics-server/datamodel-oas/plan-logical-layer.html). Đọc 2026-12-06.
- dbt Labs, [Semantic models](https://docs.getdbt.com/docs/build/semantic-models), [Simple metrics](https://docs.getdbt.com/docs/build/simple) (dbt v1.12+). Đọc 2026-12-06/07.

Giới hạn: phân loại flow/stock/value-per-unit được trình bày theo cách các tài liệu OLAP thường trích dẫn Lenz & Shoshani; cần đối chiếu bản gốc trước khi trích nguyên văn. Chi tiết Logical Table Source, content level và chronological key của OAS sẽ được kiểm chứng kỹ ở 06.01.03 và 06.01.05. Tham số con của `non_additive_dimension` thay đổi theo phiên bản dbt. Mọi số liệu là giả lập.
