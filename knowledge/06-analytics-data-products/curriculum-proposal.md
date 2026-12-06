---
title: "Domain 06 — Curriculum proposal (Domain Discovery)"
domain: "06"
status: proposal
version: "0.1"
language: vi
baseline_commit: "0a36187e000ded6dec723c8b415d1c97337438d0"
author_agent: "Claude (Domain Lead Mentor, Domain 06)"
date: "2026-12-06"
---
# Domain 06 — Analytics & Data Products: đề xuất curriculum

Đây là bản đề xuất để thảo luận, chưa phải curriculum chính thức. Mọi topic ID dạng `06.GG.TT` bên dưới là ID đề xuất (chưa đăng ký trong [taxonomy](../../framework/taxonomy.yaml)). Sáu knowledge group `06.01`–`06.06` giữ nguyên như taxonomy hiện tại. Khi owner duyệt bản đồ, việc đăng ký ID sẽ đi qua một framework PR riêng.

File này không tạo progress, assessment hay session handoff cho topic nào. Domain discovery chưa phải một learning session, nên chưa có gì để đánh giá.

## 1. Domain 06 nhìn từ một luồng giá trị

Sáu nhóm không phải sáu chủ đề ngang hàng. Chúng xếp thành một luồng: dữ liệu đã mô hình hóa vật lý (Domain 03) đi qua một lớp ngữ nghĩa, thành metric có định nghĩa, rồi được tiêu thụ qua BI hoặc self-service. Hai nhóm còn lại bao quanh luồng đó: một nhóm lo kỷ luật kỹ thuật, một nhóm lo giá trị cho người dùng.

```mermaid
flowchart LR
  P["03 Physical model<br/>(fact, dimension, grain)"] --> S["06.01 Semantic Modeling<br/>logical model"]
  S --> M["06.02 Metrics Engineering<br/>metric có định nghĩa"]
  M --> B["06.03 Business Intelligence<br/>report, dashboard"]
  M --> SS["06.04 Self-service Analytics<br/>discovery, ad-hoc, NL query"]
  D["06.05 Analytics Development<br/>test, version, docs"] -.kỷ luật kỹ thuật.-> S
  D -.-> M
  D -.-> B
  PM["06.06 Data Product Management<br/>nhu cầu, adoption, value"] -.định hướng.-> S
  PM -.-> B
  PM -.-> SS
```

Câu hỏi cốt lõi của từng nhóm:

| Group | Câu hỏi cốt lõi | Thuộc 06 | Canonical ở nơi khác |
|---|---|---|---|
| 06.01 Semantic Modeling | Người dùng hỏi bằng ngôn ngữ nghiệp vụ, hệ thống sinh ra SQL đúng bằng cách nào? | Logical grain, logical table source, relationship, aggregation rule, aggregate navigation, kiến trúc semantic layer | Physical grain, fact/dimension, star schema, conformed dimension (03.03.x); SCD, bridge (03.04) |
| 06.02 Metrics Engineering | Một con số có đúng một định nghĩa, ở mọi nơi, theo thời gian không? | Metric spec, time semantics, metric tree, consistency, metric layer | Problem framing, hypothesis (02.01/02.02); phương pháp decomposition phân tích (02.05); định nghĩa chỉ tiêu tài chính (01.04) |
| 06.03 Business Intelligence | Hình thức tiêu thụ nào giúp người dùng ra quyết định nhanh và đúng? | Consumption patterns, report, dashboard, visualization, drill, BI performance | Storytelling, recommendation (02.07); physical performance (03.06) |
| 06.04 Self-service Analytics | Mở quyền tự phục vụ đến đâu mà không vỡ tính nhất quán và bảo mật? | Operating model, discovery, governed consumption, guardrail, AI-assisted analytics | Policy, RBAC, classification (07.01/07.05); catalog, lineage (07.03); LLM engineering (08.05) |
| 06.05 Analytics Development | Tài sản phân tích (transformation, semantic model, report) có được build như phần mềm không? | Modular transformation cho analytics, data test, docs, version control, CI, change impact | Transformation patterns (04.02); Git, CI/CD tổng quát (08.03); release và deprecation ở mức tổ chức (07.07) |
| 06.06 Data Product Management | Ai dùng, dùng để quyết định gì, và có tạo giá trị không? | Product thinking, user needs, product design, adoption, value, lifecycle | Data mesh như kiến trúc (03.05); business case, ROI (09.06); stakeholder (09.04) |

Ranh giới với Domain 03 theo đúng bảng trong [multi-agent collaboration](../../framework/multi-agent-collaboration.md): 03 trả lời "bảng vật lý này có ý nghĩa gì và lưu thế nào", 06 trả lời "người dùng thấy gì, hỏi gì, và câu hỏi đó được dịch sang bảng nào". Bài học 06 chỉ giải thích phần tối thiểu của 03 rồi link sang topic canonical.

## 2. Topic tree đề xuất

Ký hiệu:

- **Core**: nên học để đạt chiều sâu "Đào sâu" của domain.
- **Ext** (Extended): học khi baseline cho thấy cần, hoặc khi gắn với dự án cụ thể.
- Prerequisite ghi ID nhóm hoặc topic. Topic Domain 03 chưa có lesson được ghi `(pending)`, không coi là đã hoàn tất.

Tổng cộng 36 topic đề xuất, trong đó 21 Core. 36 topic là bản đồ, không phải danh sách bắt buộc phải học hết.

### 06.01 Semantic Modeling (entry group)

Nhóm này là nền của cả domain. Sai ở đây thì metric, dashboard và self-service phía sau đều sai theo, và thường sai một cách im lặng (số vẫn ra, chỉ là không đúng).

| ID đề xuất | Topic | Mục tiêu học (có thể kiểm chứng) | Prerequisites | Loại |
|---|---|---|---|---|
| 06.01.01 | Physical vs Logical Model | Giải thích vì sao tách logical khỏi physical; lớp semantic là một contract và một query generator; so sánh mô hình 3 lớp (physical / business model / presentation) với semantic layer kiểu code-first | 03.03.01, 03.03.02 (pending) | Core |
| 06.01.02 | Logical Grain & Level-based Modeling | Khai báo logical grain của logical fact; hierarchy, level, level of content; phân biệt logical grain với physical grain của từng nguồn | 06.01.01, 03.03.01 | Core |
| 06.01.03 | Logical Table Sources & Aggregate Navigation | Một logical table nhiều nguồn vật lý: fragmentation, aggregate awareness, quy tắc chọn nguồn; khi nào aggregate navigation trả số sai | 06.01.02, 03.06 | Core |
| 06.01.04 | Relationships, Cardinality & Join Paths | Nhận diện fan trap, chasm trap, đường join mơ hồ, role-playing dimension, many-to-many qua bridge; chọn cách mô hình hóa để query sinh ra không double count | 06.01.02, 03.03.03 (pending), 03.04 | Core |
| 06.01.05 | Measure Aggregation Semantics | Additive, semi-additive, non-additive; ratio of sums vs sum of ratios; distinct count; thứ tự aggregate rồi tính hay tính rồi aggregate; level-based measure | 06.01.02, 03.03.05 (pending) | Core |
| 06.01.06 | Cross-subject Analysis & Drill-across | Query nhiều fact qua conformed dimension trong semantic layer; xử lý dimension không conformed; multi-pass SQL | 06.01.04, 03.03.04 (pending) | Core |
| 06.01.07 | Semantic Architecture | Semantics nằm ở đâu: trong BI tool, universal/headless semantic layer, metric store, hay trong mart; trade-off về coupling, performance, governance; semantic layer làm grounding cho LLM | 06.01.01–06.01.06 | Ext |

### 06.02 Metrics Engineering

Semantic model trả lời "aggregate thế nào". Metrics engineering trả lời "con số này nghĩa là gì, ai sở hữu, và tại sao hai báo cáo lệch nhau".

| ID đề xuất | Topic | Mục tiêu học | Prerequisites | Loại |
|---|---|---|---|---|
| 06.02.01 | Metric Definition & Specification | Viết metric spec đầy đủ: business definition, công thức, numerator/denominator, grain, filter, time semantics, currency, owner, known limitations | 06.01.05, 02.01 | Core |
| 06.02.02 | Metric Types & Time Semantics | Simple, ratio, derived, cumulative, period-over-period; as-of vs as-reported; business date, calendar vs fiscal; restatement | 06.02.01 | Core |
| 06.02.03 | Metric Trees & Decomposition | Driver tree, phân rã cộng và phân rã nhân, mix effect vs rate effect, giới hạn của metric tree khi các driver không độc lập | 06.02.01, 02.05, 01.04 | Core |
| 06.02.04 | Metric Consistency & Reconciliation | Metric drift, single definition nhiều nơi dùng, đối soát với nguồn chính thức (ví dụ sổ cái), tolerance và cách giải thích chênh lệch | 06.02.02, 07.02 | Core |
| 06.02.05 | Metric Layer Patterns | Định nghĩa metric tập trung, compile sang SQL, versioning metric, caching; so sánh metric layer với semantic layer truyền thống | 06.02.01, 06.01.07 | Ext |
| 06.02.06 | KPI Design & Metric Quality | Leading vs lagging, guardrail metric, north star, Goodhart's law, metric gây hành vi lệch | 06.02.03, 09.05 | Ext |

### 06.03 Business Intelligence

| ID đề xuất | Topic | Mục tiêu học | Prerequisites | Loại |
|---|---|---|---|---|
| 06.03.01 | Analytical Consumption Patterns | Phân biệt operational reporting, management reporting, analytical exploration, regulatory reporting, embedded analytics; chọn đúng hình thức cho đúng quyết định | 06.06.02 (khuyến nghị) | Core |
| 06.03.02 | Dashboard Design | Mục đích, đối tượng, information hierarchy, mật độ thông tin, layout KPI, context (target, kỳ trước, benchmark) | 06.03.01, 06.02.01 | Core |
| 06.03.03 | Visualization Principles | Cơ sở perception (pre-attentive attributes, thứ hạng chính xác của các encoding), chọn chart, trục và tỷ lệ trung thực, màu sắc và accessibility | 06.03.01 | Core |
| 06.03.04 | Drill-down, Drill-across & Navigation | Thiết kế drill path theo hierarchy, truyền filter context, prompt, master-detail; drill nào semantic model phải hỗ trợ | 06.01.02, 06.01.06 | Ext |
| 06.03.05 | Report Design & Reporting Correctness | Report dạng bảng cố định, tổng và tổng phụ đúng với measure semi-additive, as-of date, footnote định nghĩa | 06.01.05, 06.02.02 | Ext |
| 06.03.06 | BI Performance & Caching | Query generation, cache ở các tầng, aggregate usage, concurrency; chẩn đoán dashboard chậm từ BI xuống database | 06.01.03, 03.06, 05.02 | Ext |

### 06.04 Self-service Analytics

| ID đề xuất | Topic | Mục tiêu học | Prerequisites | Loại |
|---|---|---|---|---|
| 06.04.01 | Self-service Operating Models | Phổ từ curated → governed → open; ai build gì; promotion path từ sandbox lên certified; dấu hiệu shadow BI | 06.01.01, 09.07 | Core |
| 06.04.02 | Discovery & Semantic Usability | Đặt tên, mô tả, folder/subject area, certified dataset; đo xem người dùng có tìm và hiểu được không | 06.01.01, 07.03 | Ext |
| 06.04.03 | Governed Access in Consumption | Object-level và row-level security trong semantic layer, data-level security theo hierarchy tổ chức, masking; kiểm thử security filter | 06.01.04, 07.05 | Core |
| 06.04.04 | Ad-hoc Analysis Guardrails | Cho phép ad-hoc mà vẫn giữ metric chính thức: certified vs exploratory, dán nhãn, giới hạn tự định nghĩa metric | 06.04.01, 06.02.04 | Ext |
| 06.04.05 | AI-assisted & Conversational Analytics | Natural language query trên semantic layer; grounding bằng metric và relationship; evaluation set, failure mode (sai join, sai time filter, metric bịa) | 06.01.07, 06.02.01, 08.05, 08.07 | Ext |

06.04.05 là nơi kinh nghiệm AI application engineering của người học giao với Domain 06. Nếu owner muốn, đây có thể nâng lên Core.

### 06.05 Analytics Development

| ID đề xuất | Topic | Mục tiêu học | Prerequisites | Loại |
|---|---|---|---|---|
| 06.05.01 | Modular & Reusable Transformations | Layering staging / intermediate / mart cho analytics; DRY cho business logic; logic nên nằm ở transformation hay ở semantic layer | 04.02, 03.03.01 | Core |
| 06.05.02 | Data Testing for Analytics | Grain uniqueness, referential integrity, accepted values, reconciliation test, metric regression test, unit test cho SQL; test cho semantic model (query mẫu và kết quả kỳ vọng) | 06.05.01, 06.01.05, 07.02 | Core |
| 06.05.03 | Documentation & Lineage as Code | Docs đi cùng code, column-level description, lineage từ nguồn đến report, metric spec sống trong repo | 06.05.01, 07.03 | Ext |
| 06.05.04 | Version Control & Environments | Version hóa transformation, semantic model, report; dev/test/prod; merge semantic model nhiều người sửa; promotion artefact BI | 08.03 | Core |
| 06.05.05 | Change Impact & Release | Breaking change với metric và semantic model, impact analysis, deprecation có thông báo, backward compatibility | 06.05.04, 07.07 | Ext |
| 06.05.06 | CI for Analytics | Pipeline kiểm tra tự động: build, test, data diff giữa hai phiên bản, chặn merge khi metric lệch | 06.05.02, 06.05.04 | Ext |

### 06.06 Data Product Management

| ID đề xuất | Topic | Mục tiêu học | Prerequisites | Loại |
|---|---|---|---|---|
| 06.06.01 | Data Product Thinking | Data product là gì và không là gì; product vs project; data-as-a-product; liên hệ data mesh mà không đồng nhất với nó | 03.05 | Core |
| 06.06.02 | User Needs & Decision Mapping | Persona, jobs-to-be-done, map từ quyết định → câu hỏi → metric → dữ liệu; phỏng vấn người dùng | 02.01 | Core |
| 06.06.03 | Product Design & Contracts | Interface của data product, SLA/SLO, data contract hướng consumer, discoverability, support model | 06.06.02, 04.01, 07.06 | Ext |
| 06.06.04 | Adoption & Usage Analytics | Usage telemetry, active users, retention của dashboard, tín hiệu "không ai dùng", sunset criteria | 06.06.02 | Core |
| 06.06.05 | Value Measurement | Gắn data product với quyết định và kết quả; cost-to-serve; khi nào không đo được giá trị và cách nói trung thực về nó | 06.06.04, 09.06 | Ext |
| 06.06.06 | Product Lifecycle & Portfolio | Roadmap, ưu tiên theo value/effort, gộp hoặc khai tử report trùng lặp | 06.06.05, 07.07, 09.05 | Ext |

## 3. Learning sequence

Thứ tự dưới đây đi theo phụ thuộc, không theo lịch. Chưa cam kết thời gian. Mỗi session học một topic, đúng [session protocol](../../learning/session-protocol.md).

```mermaid
flowchart TD
  subgraph P1["Phase 1: Semantic core"]
    A1[06.01.01 Physical vs Logical] --> A2[06.01.02 Logical Grain]
    A2 --> A5[06.01.05 Measure Aggregation]
    A2 --> A4[06.01.04 Relationships & Join Paths]
    A2 --> A3[06.01.03 LTS & Aggregate Navigation]
    A4 --> A6[06.01.06 Drill-across]
  end
  subgraph P2["Phase 2: Metric correctness"]
    B1[06.02.01 Metric Spec] --> B2[06.02.02 Time Semantics]
    B1 --> B3[06.02.03 Metric Trees]
    B2 --> B4[06.02.04 Consistency & Reconciliation]
  end
  subgraph P3["Phase 3: Engineering discipline"]
    C1[06.05.01 Modular Transformations] --> C2[06.05.02 Data Testing]
    C4[06.05.04 Version Control] --> C6[06.05.06 CI]
    C2 --> C6
  end
  subgraph P4["Phase 4: Consumption & product"]
    D0[06.06.01 Product Thinking] --> D1[06.06.02 User Needs]
    D1 --> D2[06.03.01 Consumption Patterns]
    D2 --> D3[06.03.02 Dashboard Design]
    D2 --> D4[06.03.03 Visualization]
    D5[06.04.01 Self-service Model] --> D6[06.04.03 Governed Access]
    D1 --> D7[06.06.04 Adoption]
  end
  A5 --> B1
  A6 --> B4
  A5 --> C2
  B1 --> D3
  A4 --> D6
```

Lý do xếp như vậy:

- **Phase 1 trước tiên** vì đây là chỗ đúng/sai về con số được quyết định. Nó cũng nối thẳng với 03.03.01 mà người học đang học ở Track A, nên hai track bổ trợ nhau thay vì chạy song song rời rạc.
- **Phase 2 ngay sau** vì metric spec cần aggregation semantics làm nền. Phân biệt "measure" (06.01) và "metric" (06.02) chỉ rõ khi đã học xong 06.01.05.
- **Phase 3** đặt giữa vì test semantic model và metric regression chỉ có nghĩa khi đã biết thế nào là đúng. Người có nền software engineering thường đi nhanh ở phase này, nên có thể rút gọn nếu baseline tốt.
- **Phase 4** để sau không phải vì kém quan trọng. Dashboard và adoption phụ thuộc vào việc số đúng và có định nghĩa. Nếu baseline cho thấy khoảng trống lớn ở product thinking, có thể kéo 06.06.02 lên học xen trong Phase 2.

Các topic Ext học theo nhu cầu, sau khi Core của nhóm tương ứng đã có tiến độ.

## 4. Prerequisites và trạng thái hiện tại

| Prerequisite | Dùng cho | Trạng thái trên main (baseline commit) | Cách xử lý |
|---|---|---|---|
| 03.03.01 Grain & Business Process | 06.01.01, 06.01.02, 06.05.01 | Registered, có lesson, đang `studying` (ChatGPT) | Link tới lesson, không sửa |
| 03.03.02 Fact & Dimension | 06.01.01 | Registered, chưa có lesson | Bài 06 giải thích tối thiểu, đánh dấu pending |
| 03.03.03 Star & Snowflake | 06.01.04 | Registered, chưa có lesson | Như trên |
| 03.03.04 Conformed Dimensions | 06.01.06 | Registered, chưa có lesson | Như trên |
| 03.03.05 Measure & Aggregation | 06.01.05 | Registered, chưa có lesson | Phối hợp ranh giới: 03.03.05 giữ additivity ở mức fact, 06.01.05 giữ aggregation rule trong semantic layer |
| 03.04, 03.05, 03.06 | 06.01.03/04, 06.06.01, 06.03.06 | Chỉ có group | Giải thích tối thiểu |
| 02.01, 02.05 | 06.02.x, 06.06.02 | Group, track C planned | Giải thích tối thiểu |
| 07.02, 07.03, 07.05, 07.07 | 06.02.04, 06.04.x, 06.05.x | Group, chưa assign | Giải thích tối thiểu |
| 08.03, 08.05, 08.07 | 06.05.04, 06.04.05 | Group, chưa assign | Người học có thể đã có nền; xác minh qua baseline |

Không coi prerequisite nào là đã đạt chỉ vì người học có kinh nghiệm nghề. Prerequisite chỉ được xem là đã kiểm chứng khi có bằng chứng theo [rubric](../../framework/assessment-rubric.md).

## 5. Cross-domain map

| Concept | Canonical home | Góc nhìn của 06 | Câu hỏi cần phối hợp |
|---|---|---|---|
| Grain | 03.03.01 | 06.01.02 logical grain, chọn nguồn | Logical grain có cần là một trường bắt buộc trong fact spec của 03 không? |
| Fact additivity | 03.03.05 | 06.01.05 aggregation rule, 06.02 công thức metric | Chia nội dung thế nào để không viết hai lần? |
| Conformed dimension | 03.03.04 | 06.01.06 drill-across | Semantic layer xử lý thế nào khi dimension chỉ conform một phần |
| Aggregate table | 03.06 | 06.01.03 aggregate navigation | Ai sở hữu quyết định tạo aggregate: mart hay semantic layer? |
| KPI tài chính (NIM, CASA, NPL) | 01.04 | 06.02.01 metric spec | 01 định nghĩa nghiệp vụ, 06 định nghĩa tính toán |
| Decomposition | 02.05 | 06.02.03 metric tree như tài sản tái sử dụng | |
| Row-level security | 07.05 | 06.04.03 thực thi ở lớp tiêu thụ | |
| Lineage, glossary | 07.03 | 06.05.03, 06.04.02 | |
| Release, deprecation | 07.07 | 06.05.05, 06.06.06 | |
| LLM, evaluation | 08.05, 08.07 | 06.04.05, 06.01.07 | Semantic layer làm grounding cho text-to-SQL thuộc 06 hay 08? |
| Data mesh | 03.05 | 06.06.01 | |
| ROI, business case | 09.06 | 06.06.05 | |

Các câu hỏi phối hợp ở cột cuối sẽ được ghi lại để trao đổi qua PR hoặc review chéo, không tự sửa domain khác.

## 6. Bài tập thực hành

Toàn bộ bài tập dùng chung một case giả lập để kiến thức nối được với nhau và với bài tập mart tín dụng trong lesson [03.03.01](../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md). Domain 06 xây tiếp lên trên kết quả của mart đó, không sửa nó.

**Case chung: Ngân hàng giả lập "NH Phương Nam".** Retail lending và deposits. Fact giả lập: giải ngân (transaction), thu nợ (transaction), dư nợ cuối ngày (periodic snapshot), số dư tiền gửi cuối ngày (periodic snapshot), hồ sơ vay (accumulating snapshot). Dimension: date, customer, product, branch (hierarchy vùng → chi nhánh → phòng giao dịch), officer (có lịch sử phân công), currency. Metric: dư nợ cuối kỳ, dư nợ bình quân, doanh số giải ngân, NPL ratio, CASA ratio, NIM rút gọn, lead time hồ sơ.

| # | Gắn với | Bài tập | Deliverable | Tiêu chí đánh giá |
|---|---|---|---|---|
| E1 | 06.01.01–02 | Vẽ logical model cho 5 fact trên, tách rõ physical / logical / presentation | Sơ đồ, logical grain statement từng logical fact, giải thích quyết định | Logical grain đúng; không lộ chi tiết vật lý lên presentation; lý do có trade-off |
| E2 | 06.01.03 | Thêm aggregate tháng × chi nhánh cho dư nợ; khai báo LTS và level of content | Cấu hình logical (mô tả trung lập), 3 query mẫu và nguồn được chọn | Nêu đúng query nào trúng aggregate, query nào phải xuống chi tiết, và một case aggregate trả số sai |
| E3 | 06.01.04–06 | Bộ 6 câu hỏi nghiệp vụ gài bẫy: fan trap, chasm trap, dư nợ cộng theo ngày, NPL bình quân sai, distinct count khách hàng qua nhiều sản phẩm, drill-across giải ngân và thu nợ | SQL kỳ vọng hoặc mô tả query, kết quả số học với dữ liệu nhỏ cho sẵn | Phát hiện đủ bẫy; giải thích được vì sao sai chứ không chỉ sửa |
| E4 | 06.02.01–02 | Viết metric spec cho NPL ratio, CASA ratio, dư nợ bình quân | 3 spec theo template đề xuất | Đủ trường; time semantics rõ; nêu limitation |
| E5 | 06.02.03 | Dựng metric tree cho NII; phân rã biến động NII tháng này so với tháng trước thành volume effect, rate effect, mix effect | Tree, bảng số giả lập, diễn giải | Phân rã cộng khớp tổng; nêu giả định và phần dư |
| E6 | 06.02.04 | Hai báo cáo NPL lệch 0,3 điểm %. Cho sẵn định nghĩa và dữ liệu của cả hai. Tìm nguyên nhân | Biên bản đối soát | Tìm đủ nguồn chênh (cutoff, nợ đã xử lý rủi ro, quy đổi ngoại tệ); đề xuất định nghĩa chuẩn |
| E7 | 06.05.02, 06.05.06 | Viết test suite cho mart + semantic model: grain, referential, reconciliation, metric regression | Danh sách test, ngưỡng, nơi chạy trong CI | Bắt được lỗi E3 nếu có ai tái tạo; test không trùng lặp vô ích |
| E8 | 06.05.05 | Đổi định nghĩa "dư nợ" để loại trừ nợ đã bán. Phân tích impact | Impact analysis, kế hoạch release và thông báo | Liệt kê đủ downstream; có phương án chuyển tiếp |
| E9 | 06.03.01–03 | Một dashboard giả lập 14 chart cho giám đốc chi nhánh. Thiết kế lại cho hai đối tượng: giám đốc chi nhánh và giám đốc khối | Wireframe, lý do chọn chart, drill path | Mỗi chart gắn với một quyết định; encoding hợp lý; có context |
| E10 | 06.04.01, 06.04.03 | Thiết kế self-service cho RM: thấy khách hàng của mình, trưởng phòng thấy cả phòng | Mô hình quyền, quy trình sandbox → certified, test case cho security filter | Không rò dữ liệu khi đổi hierarchy; có promotion criteria |
| E11 | 06.04.05 | Bộ evaluation 20 câu hỏi tiếng Việt cho NL query trên semantic model của E1 | Câu hỏi, đáp án kỳ vọng, phân loại failure mode | Có câu bẫy time filter, join, metric không tồn tại; đo được |
| E12 | 06.06.02–04 | Product canvas cho "Credit portfolio monitoring" | Persona, quyết định, metric, SLA, adoption metric, sunset criteria | Map được quyết định → metric; adoption đo được |

Capstone (sau Phase 4): ghép E1, E4, E7, E9, E12 thành một data product hoàn chỉnh trên case NH Phương Nam, kèm một design review có trade-off. Đây là bằng chứng tổng hợp tốt cho các trục Practical Skill và Knowledge.

Mọi lời giải và dữ liệu đều giả lập. Không dùng tên hệ thống, schema hay số liệu thật.

## 7. Giả thuyết về khoảng trống năng lực (chưa phải đánh giá)

Các dòng dưới đây là giả thuyết để kiểm chứng trong baseline, không phải nhận định về người học. Theo rubric, tất cả trục hiện là `null`.

Người có nhiều năm làm BI/data engineering trên một nền tảng cụ thể thường có kỹ năng thực tế mạnh, nhưng hay gặp các khoảng trống sau:

1. Diễn đạt nguyên lý độc lập công cụ. Biết cấu hình LTS, nhưng khó giải thích vì sao aggregate navigation đúng hay sai bằng ngôn ngữ chung.
2. Metric tree và toán phân rã (mix/rate effect), vì phần này thường do phòng tài chính làm.
3. Test có hệ thống cho semantic layer, khác với test cho pipeline.
4. Perception và visualization có cơ sở lý thuyết, thay vì theo kinh nghiệm.
5. Product thinking: đo adoption và giá trị, quyết định khai tử report.
6. Semantic layer cho AI consumption, nơi kinh nghiệm AI engineering có thể thành lợi thế khác biệt.

## 8. Câu hỏi baseline trước khi chốt topic đầu tiên

Người học trả lời trong conversation. Câu trả lời không commit vào repo public; nếu cần lưu, lưu ở kho riêng.

1. Bạn đã thiết kế semantic model ở mức nào: dùng model có sẵn, sửa, hay tự thiết kế từ đầu một subject area? Trên bao nhiêu nền tảng?
2. Hãy mô tả bằng lời (không cần tên công cụ) cách semantic layer chọn nguồn khi có cả bảng chi tiết và bảng aggregate.
3. Bạn đã gặp lỗi số liệu nào do join hoặc aggregation trong semantic layer? Bạn phát hiện bằng cách nào?
4. Ở đơn vị của bạn, khi hai báo cáo lệch nhau về một KPI, ai quyết định số nào đúng? Có metric spec viết ra không?
5. Semantic model và report của bạn có nằm trong version control và có test tự động không?
6. Bạn có đo việc dashboard được dùng hay không, và đã từng khai tử report nào chưa?
7. Bạn đã thử cho LLM truy vấn dữ liệu qua semantic layer hoặc metadata chưa? Kết quả ra sao?

Phân biệt khi ghi nhận: câu trả lời là learner-reported claim, không phải demonstrated evidence.

## 9. Topic đầu tiên đề xuất

**Đề xuất: 06.01.01 Physical vs Logical Model.**

Lý do:

- Mọi topic khác trong 06.01 dựa trên nó. Nếu tách logical/physical chưa rõ ở mức nguyên lý thì logical grain, LTS hay aggregation rule đều chỉ là "cách cấu hình".
- Đây đúng là chỗ mục tiêu của người học (hệ thống hóa kinh nghiệm, rút ra nguyên lý chuyển giao được) tạo nhiều giá trị nhất. Kinh nghiệm với mô hình 3 lớp của một công cụ BI được dịch thành nguyên lý trung lập, rồi đối chiếu với semantic layer kiểu code-first.
- Chỉ cần 03.03.01 đã có lesson. Không phải chờ các topic Domain 03 còn pending.
- Session này cũng là baseline tự nhiên cho cả nhóm 06.01, nên giúp xác định nhanh nên đi sâu hay đi lướt các topic sau.

Phương án thay thế: nếu baseline (câu 1–3 ở trên) cho thấy phần này đã vững ở mức giải thích được trade-off, bắt đầu bằng **06.01.05 Measure Aggregation Semantics**. Topic này có tỷ lệ "lỗi im lặng" cao nhất và nối trực tiếp với phần aggregation trong lesson 03.03.01.

## 10. Câu hỏi mở cho owner

1. Đồng ý với cách đánh ID `06.GG.TT` và thứ tự topic trong từng group không? (ID chỉ chính thức sau framework PR.)
2. 36 topic có quá chi tiết không? Phương án gọn: chỉ đăng ký 21 topic Core trước, Ext để dạng phạm vi nghiên cứu.
3. 06.04.05 AI-assisted analytics nên là Core (tận dụng thế mạnh AI engineering) hay để Ext?
4. Ranh giới 03.03.05 và 06.01.05 cần thống nhất với Domain 03 lead trước khi viết lesson. Owner muốn tự điều phối hay để Claude đề xuất qua một issue/PR review?
5. Dùng ví dụ giả lập trên Oracle Analytics như một minh họa tùy chọn sau phần nguyên lý trung lập có phù hợp không? Có nền tảng nào khác nên đối chiếu?
6. Regulatory reporting (06.03.05) có nên tách sang 01.05 Risk & Compliance không?

## 11. Nguồn tham khảo dự kiến

Các nguồn dưới đây là định hướng cho lesson sau này. Cần kiểm chứng bản và link trước khi trích dẫn, đúng tinh thần [bibliography](../../references/bibliography.md).

- Ralph Kimball, Margy Ross, *The Data Warehouse Toolkit*, 3rd ed. (aggregate navigation, drill-across, additivity).
- Tài liệu chính thức về semantic layer của các nền tảng BI và semantic layer kiểu code-first (để đối chiếu, không coi là chuẩn).
- Stephen Few, *Information Dashboard Design*; Edward Tufte, *The Visual Display of Quantitative Information*; Cleveland & McGill (1984) về độ chính xác của graphical perception.
- Zhamak Dehghani, *Data Mesh* (khái niệm data product).
- Tài liệu cộng đồng analytics engineering về testing, version control và metric layer.

## 12. Known gaps của bản đề xuất này

- Chưa có baseline từ người học, nên Core/Ext và thứ tự Phase 3–4 có thể đổi.
- Chưa kiểm chứng các nguồn web trong lần discovery này.
- Chưa phối hợp ranh giới với Domain 03 lead; các câu hỏi phối hợp ở mục 5 vẫn mở.
- Chưa có template metric spec; đề xuất thêm `templates/metric-spec.md` trong framework PR đăng ký topic.
