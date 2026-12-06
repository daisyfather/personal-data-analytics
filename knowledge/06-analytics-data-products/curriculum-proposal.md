---
title: "Domain 06 — Curriculum proposal (Domain Discovery)"
domain: "06"
status: proposal
version: "0.2"
language: vi
baseline_commit: "0a36187e000ded6dec723c8b415d1c97337438d0"
author_agent: "Claude (Domain Lead Mentor, Domain 06)"
date: "2026-12-06"
---
# Domain 06 — Analytics & Data Products: đề xuất curriculum

Đây là bản đề xuất để thảo luận, chưa phải curriculum chính thức. Mọi topic ID dạng `06.GG.TT` bên dưới là ID đề xuất (chưa đăng ký trong [taxonomy](../../framework/taxonomy.yaml)). Sáu knowledge group `06.01`–`06.06` giữ nguyên như taxonomy hiện tại. Owner đã chấp nhận cấu trúc ID `06.GG.TT` và giữ đủ 36 topic trong bản đồ. Việc đăng ký sẽ làm theo từng đợt, mỗi đợt qua một framework PR riêng do owner duyệt.

File này không tạo progress, assessment hay session handoff cho topic nào. Domain discovery chưa phải một learning session, nên chưa có gì để đánh giá. Mọi hồ sơ đánh giá cá nhân (baseline, câu trả lời, minh chứng, level đề xuất) chỉ nằm ở kho riêng của người học, không bao giờ commit vào repo public này.

Lịch sử thay đổi của bản đề xuất ở [mục 13](#13-lịch-sử-thay-đổi).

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
| 06.01 Semantic Modeling | Người dùng hỏi bằng ngôn ngữ nghiệp vụ, hệ thống sinh ra SQL đúng bằng cách nào? | Logical grain, logical table source, relationship, semantic aggregation rule, query resolution, aggregate navigation, kiến trúc semantic layer, semantic contract cho AI | Stored fact grain, fact/dimension, star schema, conformed dimension, measure additivity (03.03.x); SCD, bridge (03.04); physical aggregate design (03.06) |
| 06.02 Metrics Engineering | Một con số có đúng một định nghĩa, ở mọi nơi, theo thời gian không? | Metric spec, business metric implementation, time semantics, metric tree, consistency, metric layer | Problem framing, hypothesis (02.01/02.02); phương pháp decomposition phân tích (02.05); định nghĩa nghiệp vụ chỉ tiêu tài chính và quy định (01.04/01.05) |
| 06.03 Business Intelligence | Hình thức tiêu thụ nào giúp người dùng ra quyết định nhanh và đúng? | Consumption patterns, report, dashboard, visualization, drill, reporting implementation và correctness (kể cả regulatory report), BI performance | Storytelling, recommendation (02.07); định nghĩa nghiệp vụ regulatory (01.05); physical performance (03.06) |
| 06.04 Self-service Analytics | Mở quyền tự phục vụ đến đâu mà không vỡ tính nhất quán và bảo mật? | Operating model, discovery, governed consumption, guardrail, AI-assisted analytics ở mức semantic contract | Policy, RBAC, classification (07.01/07.05); catalog, lineage (07.03); AI implementation, query generation, guardrail, AI evaluation (08.05/08.07) |
| 06.05 Analytics Development | Tài sản phân tích (transformation, semantic model, report) có được build như phần mềm không? | Thực hành kỹ thuật hằng ngày cho analytics, kiến trúc test, docs, version control, CI, change impact | Transformation patterns (04.02); Git, CI/CD tổng quát (08.03); release và deprecation ở mức tổ chức (07.07) |
| 06.06 Data Product Management | Ai dùng, dùng để quyết định gì, và có tạo giá trị không? | Product thinking, user needs, product design, adoption, value, lifecycle | Data mesh như kiến trúc (03.05); business case, ROI (09.06); stakeholder (09.04) |

Ranh giới với Domain 03 đã được Domain 03 lead đề xuất cụ thể (xem [mục 6](#6-cross-domain-ownership-và-map)). Nói gọn: 03 trả lời "bảng vật lý này có ý nghĩa gì và lưu thế nào", 06 trả lời "người dùng thấy gì, hỏi gì, và câu hỏi đó được dịch sang bảng nào". Bài học 06 chỉ giải thích phần tối thiểu của 03 rồi link sang topic canonical.

## 2. Ba lớp kiến thức: nguyên lý, pattern, công nghệ

Mục tiêu của người học là kiến thức chuyển giao được, không phải thành thạo một công cụ. Vì vậy mỗi topic của 06.01 (và khi phù hợp, 06.02–06.05) được dạy theo ba lớp, theo đúng thứ tự:

| Lớp | Câu hỏi | Ví dụ với aggregate navigation |
|---|---|---|
| L-U Universal principles | Điều gì luôn đúng, bất kể công cụ? | Một câu hỏi chỉ được trả lời từ nguồn có grain đủ mịn cho mọi dimension và filter của câu hỏi; nếu không, kết quả sai hoặc thiếu |
| L-P Implementation patterns | Các hệ thống thường hiện thực nguyên lý đó theo những cách nào, và trade-off ra sao? | Khai báo nguồn theo level (declarative content level), pre-aggregation tự động, aggregate do mart tạo và BI chỉ đọc |
| L-T Technology-specific mapping | Trên công cụ cụ thể thì khái niệm đó tên gì, cấu hình ở đâu, có giới hạn riêng nào? | Oracle Analytics: nhiều Logical Table Source trên một logical table, khai báo content level, Aggregate Persistence |

Oracle Analytics (RPD / Semantic Modeler) là tham chiếu thực hành chính, vì đó là nơi người học có kinh nghiệm. Khái niệm riêng của Oracle luôn được ghi rõ là L-T, không trộn vào phần nguyên lý. Các nền tảng khác chỉ dùng để đối chiếu khi chúng làm rõ một trade-off kiến trúc.

Bảng mapping khởi đầu cho 06.01. Tên khái niệm cần kiểm chứng lại với tài liệu chính thức trước khi đưa vào lesson.

| Nguyên lý (L-U) | Pattern (L-P) | Oracle Analytics (L-T chính) | Đối chiếu (L-T tùy chọn) |
|---|---|---|---|
| Tách logical khỏi physical | Mô hình nhiều lớp; semantic layer code-first | Physical / Business Model and Mapping / Presentation layer | dbt Semantic Layer (MetricFlow), LookML, Power BI semantic model |
| Logical grain theo level | Hierarchy khai báo; level-based measure | Dimension hierarchy, level, level-based measure | Power BI hierarchy và DAX context; MetricFlow entity và time granularity |
| Chọn nguồn theo grain đủ mịn | Declarative content level; pre-aggregation | Logical Table Source, content level, fragmentation, Aggregate Persistence | Cube pre-aggregations; aggregate awareness của các BI tool |
| Join path không làm double count | Join graph có hướng; symmetric aggregates; tách fact | Logical join trong BMM, implicit fact column | LookML symmetric aggregates; Power BI filter direction |
| Aggregation đúng theo additivity | Aggregation rule gắn vào measure; rule theo dimension | Aggregation rule, dimension-based aggregation (ví dụ LAST theo thời gian) | DAX `LASTNONBLANK`; MetricFlow `non_additive_dimension` |
| Drill-across qua dimension chung | Multi-pass query, stitch theo conformed dimension | Multi-fact query, fact stitching | MetricFlow multi-hop join; LookML merged results |
| Bảo mật ở lớp tiêu thụ | Row filter theo thuộc tính người dùng | Data filter, session variable, initialization block | Power BI RLS; Looker access filter |

## 3. Topic tree đề xuất

Ký hiệu:

- **Core**: nền tảng cần có cho mục tiêu dài hạn là Data & Analytics Leadership. Với một số topic Core, chỉ phần nền tảng là Core; phần triển khai nâng cao ghi rõ là Ext trong cột Mục tiêu.
- **Ext** (Extended): học khi baseline cho thấy cần, khi gắn với dự án cụ thể, hoặc khi muốn đi sâu triển khai.
- **Ext\*** (Extended, strategic priority): vẫn là Ext, nhưng được ưu tiên đầu tiên khi mở các topic Ext.

Prerequisites được tách thành Required / Recommended / Related ở [mục 5](#5-prerequisites).

Tổng cộng 36 topic, trong đó 22 Core, 13 Ext, 1 Ext\*. So với v0.1 (21 Core): 4 topic lên Core vì liên quan trực tiếp đến năng lực lãnh đạo, 3 topic xuống Ext vì phần hằng ngày đã chuyển thành thực hành xuyên suốt (xem [mục 4.2](#42-engineering-practices-xuyên-suốt)). Số lượng session bắt buộc gần như không đổi.

### 06.01 Semantic Modeling (entry group)

Nhóm này là nền của cả domain. Sai ở đây thì metric, dashboard và self-service phía sau đều sai theo, và thường sai một cách im lặng (số vẫn ra, chỉ là không đúng).

| ID đề xuất | Topic | Mục tiêu học (có thể kiểm chứng) | Loại |
|---|---|---|---|
| 06.01.01 | Physical vs Logical Model | Giải thích vì sao tách logical khỏi physical; lớp semantic là một contract và một query generator; so sánh mô hình 3 lớp (physical / business model / presentation) với semantic layer kiểu code-first | Core |
| 06.01.02 | Logical Grain & Level-based Modeling | Khai báo logical grain của logical fact; hierarchy, level, level of content; phân biệt logical grain với stored grain của từng nguồn | Core |
| 06.01.03 | Logical Table Sources & Aggregate Navigation | Một logical table nhiều nguồn vật lý: fragmentation, aggregate awareness, quy tắc chọn nguồn; khi nào aggregate navigation trả số sai | Core |
| 06.01.04 | Relationships, Cardinality & Join Paths | Nhận diện fan trap, chasm trap, đường join mơ hồ, role-playing dimension, many-to-many qua bridge; chọn cách mô hình hóa để query sinh ra không double count | Core |
| 06.01.05 | Measure Aggregation Semantics | Semantic aggregation rule cho additive, semi-additive, non-additive; ratio of sums vs sum of ratios; distinct count; thứ tự aggregate rồi tính hay tính rồi aggregate; level-based measure | Core |
| 06.01.06 | Cross-subject Analysis & Drill-across | Query nhiều fact qua conformed dimension trong semantic layer; xử lý dimension không conformed; multi-pass SQL | Core |
| 06.01.07 | Semantic Architecture | Core (nền tảng): semantics nằm ở đâu (BI tool, universal/headless semantic layer, metric store, mart); tiêu chí quyết định về coupling, performance, governance; semantic contract cho AI consumption. Ext (nâng cao): triển khai chi tiết một headless semantic layer, xem 06.02.05 | Core |

### 06.02 Metrics Engineering

Semantic model trả lời "aggregate thế nào". Metrics engineering trả lời "con số này nghĩa là gì, ai sở hữu, và tại sao hai báo cáo lệch nhau".

| ID đề xuất | Topic | Mục tiêu học | Loại |
|---|---|---|---|
| 06.02.01 | Metric Definition & Specification | Viết metric spec đầy đủ: business definition (tham chiếu 01 nếu có), công thức, numerator/denominator, logical grain, filter, time semantics, currency, owner, known limitations | Core |
| 06.02.02 | Metric Types & Time Semantics | Simple, ratio, derived, cumulative, period-over-period; as-of vs as-reported; business date, calendar vs fiscal; restatement | Core |
| 06.02.03 | Metric Trees & Decomposition | Driver tree, phân rã cộng và phân rã nhân, mix effect vs rate effect, giới hạn của metric tree khi các driver không độc lập | Core |
| 06.02.04 | Metric Consistency & Reconciliation | Metric drift, single definition nhiều nơi dùng, đối soát với nguồn chính thức (ví dụ sổ cái), tolerance và cách giải thích chênh lệch | Core |
| 06.02.05 | Metric Layer Patterns | Định nghĩa metric tập trung, compile sang SQL, versioning metric, caching; so sánh metric layer với semantic layer truyền thống | Ext |
| 06.02.06 | KPI Design & Metric Quality | Core (nền tảng): leading vs lagging, guardrail metric, Goodhart's law, metric gây hành vi lệch, cách chọn KPI cho một mục tiêu. Ext (nâng cao): thiết kế north star và hệ KPI gắn với cơ chế khuyến khích, liên kết 09.05 | Core |

### 06.03 Business Intelligence

| ID đề xuất | Topic | Mục tiêu học | Loại |
|---|---|---|---|
| 06.03.01 | Analytical Consumption Patterns | Phân biệt operational reporting, management reporting, analytical exploration, regulatory reporting, embedded analytics; chọn đúng hình thức cho đúng quyết định | Core |
| 06.03.02 | Dashboard Design | Mục đích, đối tượng, information hierarchy, mật độ thông tin, layout KPI, context (target, kỳ trước, benchmark) | Core |
| 06.03.03 | Visualization Principles | Cơ sở perception (pre-attentive attributes, thứ hạng chính xác của các encoding), chọn chart, trục và tỷ lệ trung thực, màu sắc và accessibility | Core |
| 06.03.04 | Drill-down, Drill-across & Navigation | Thiết kế drill path theo hierarchy, truyền filter context, prompt, master-detail; drill nào semantic model phải hỗ trợ | Ext |
| 06.03.05 | Report Design & Reporting Correctness | Report dạng bảng cố định, tổng và tổng phụ đúng với measure semi-additive, as-of date, footnote định nghĩa; triển khai regulatory report từ định nghĩa nghiệp vụ của 01.05. Nền tảng correctness đã nằm trong 06.01.05 và 06.02.02, nên topic này giữ Ext | Ext |
| 06.03.06 | BI Performance & Caching | Query generation, cache ở các tầng, aggregate usage, concurrency; chẩn đoán dashboard chậm từ BI xuống database | Ext |

### 06.04 Self-service Analytics

| ID đề xuất | Topic | Mục tiêu học | Loại |
|---|---|---|---|
| 06.04.01 | Self-service Operating Models | Phổ từ curated → governed → open; ai build gì; promotion path từ sandbox lên certified; dấu hiệu shadow BI | Core |
| 06.04.02 | Discovery & Semantic Usability | Đặt tên, mô tả, folder/subject area, certified dataset, trust signal (freshness, DQ status) hiển thị cho người dùng; đo xem người dùng có tìm và hiểu được không | Ext |
| 06.04.03 | Governed Access in Consumption | Object-level và row-level security trong semantic layer, data-level security theo hierarchy tổ chức, masking; kiểm thử security filter | Core |
| 06.04.04 | Ad-hoc Analysis Guardrails | Cho phép ad-hoc mà vẫn giữ metric chính thức: certified vs exploratory, dán nhãn, giới hạn tự định nghĩa metric | Ext |
| 06.04.05 | AI-assisted & Conversational Analytics | Semantic contract cho AI consumption: metric, relationship, mô tả và ràng buộc mà một NL query system được phép dùng; golden questions làm acceptance criteria ở mức contract; failure mode do contract thiếu (sai join, sai time filter, metric bịa). Implementation, query generation, guardrail và AI evaluation thuộc 08 | Ext\* |

06.04.05 là nơi kinh nghiệm AI application engineering của người học giao với Domain 06. Theo quyết định của owner, topic giữ Ext với strategic priority: là topic Ext đầu tiên được mở, ngay khi 06.01.07 và 06.02.01 có tiến độ.

### 06.05 Analytics Development

Nhóm này có hai tầng. Thực hành hằng ngày (test cơ bản, docs, version control) áp dụng xuyên suốt mọi topic, xem [mục 4.2](#42-engineering-practices-xuyên-suốt). Các topic dưới đây là phần học chuyên sâu.

| ID đề xuất | Topic | Mục tiêu học | Loại |
|---|---|---|---|
| 06.05.01 | Modular & Reusable Transformations | Layering staging / intermediate / mart cho analytics; DRY cho business logic; logic nên nằm ở transformation hay ở semantic layer | Ext |
| 06.05.02 | Testing Architecture for Analytics | Chiến lược test nhiều tầng: grain, referential, reconciliation, metric regression, unit test cho SQL, test semantic model bằng query mẫu và kết quả kỳ vọng; chọn ngưỡng, tránh test trùng lặp | Ext |
| 06.05.03 | Documentation & Lineage as Code | Docs đi cùng code, column-level description, lineage từ nguồn đến report, metric spec sống trong repo | Ext |
| 06.05.04 | Version Control & Environments | Phần nâng cao: merge semantic model nhiều người sửa, dev/test/prod cho artefact BI, promotion và rollback | Ext |
| 06.05.05 | Change Impact & Release | Core (nền tảng): breaking change với metric và semantic model, impact analysis, deprecation có thông báo, backward compatibility, quyết định release. Ext (nâng cao): tự động hóa release, xem 06.05.06 | Core |
| 06.05.06 | CI for Analytics | Pipeline kiểm tra tự động: build, test, data diff giữa hai phiên bản, chặn merge khi metric lệch | Ext |

### 06.06 Data Product Management

| ID đề xuất | Topic | Mục tiêu học | Loại |
|---|---|---|---|
| 06.06.01 | Data Product Thinking | Data product là gì và không là gì; product vs project; data-as-a-product; liên hệ data mesh mà không đồng nhất với nó | Core |
| 06.06.02 | User Needs & Decision Mapping | Persona, jobs-to-be-done, map từ quyết định → câu hỏi → metric → dữ liệu; phỏng vấn người dùng | Core |
| 06.06.03 | Product Design & Contracts | Interface của data product, SLA/SLO, data contract hướng consumer, discoverability, support model | Ext |
| 06.06.04 | Adoption & Usage Analytics | Usage telemetry, active users, retention của dashboard, tín hiệu "không ai dùng", sunset criteria | Core |
| 06.06.05 | Value Measurement | Core (nền tảng): gắn data product với quyết định và kết quả; phân biệt output, outcome, impact; nói trung thực khi không đo được giá trị. Ext (nâng cao): mô hình cost-to-serve và ROI, liên kết 09.06 | Core |
| 06.06.06 | Product Lifecycle & Portfolio | Roadmap, ưu tiên theo value/effort, gộp hoặc khai tử report trùng lặp | Ext |

## 4. Learning sequence

Thứ tự đi theo phụ thuộc, không theo lịch. Chưa cam kết thời gian. Mỗi learning session học một topic, đúng [session protocol](../../learning/session-protocol.md).

### 4.1 Các phase

```mermaid
flowchart TD
  subgraph P0["Phase 00: Product & Semantic Orientation (ngắn)"]
    O1[Baseline năng lực] --> O2[06.06.01 + 06.06.02 mức định hướng]
    O1 --> O3[06.01.07 overview]
  end
  subgraph P1["Phase 1: Semantic core (ưu tiên kỹ thuật số 1)"]
    A1[06.01.01 Physical vs Logical] --> A2[06.01.02 Logical Grain]
    A2 --> A5[06.01.05 Measure Aggregation]
    A2 --> A4[06.01.04 Relationships & Join Paths]
    A2 --> A3[06.01.03 LTS & Aggregate Navigation]
    A4 --> A6[06.01.06 Drill-across]
    A6 --> A7[06.01.07 Semantic Architecture]
  end
  subgraph P2["Phase 2: Metrics engineering (ưu tiên kỹ thuật số 2)"]
    B1[06.02.01 Metric Spec] --> B2[06.02.02 Time Semantics]
    B1 --> B3[06.02.03 Metric Trees]
    B2 --> B4[06.02.04 Consistency & Reconciliation]
    B3 --> B6[06.02.06 KPI Design]
  end
  subgraph P3["Phase 3: Change & engineering depth"]
    C5[06.05.05 Change Impact & Release]
    C2[06.05.02 Testing Architecture, Ext] --> C6[06.05.06 CI, Ext]
  end
  subgraph P4["Phase 4: Consumption & product"]
    D1[06.06.02 User Needs] --> D2[06.03.01 Consumption Patterns]
    D2 --> D3[06.03.02 Dashboard Design]
    D2 --> D4[06.03.03 Visualization]
    D5[06.04.01 Self-service Model] --> D6[06.04.03 Governed Access]
    D1 --> D7[06.06.04 Adoption] --> D8[06.06.05 Value Measurement]
  end
  O1 --> A1
  A5 --> B1
  A6 --> B4
  B4 --> C5
  B1 --> D3
  A4 --> D6
```

**Phase 00 — Product & Semantic Orientation.** Mục đích là định hướng, không phải học trọn. Gồm: buổi baseline năng lực (7 câu ở [mục 9](#9-câu-hỏi-baseline)), một buổi ngắn về 06.06.01 và 06.06.02 ở mức "data product phục vụ quyết định nào", và một buổi overview 06.01.07 để người học thấy toàn cảnh semantic layer đứng ở đâu trước khi đi vào chi tiết. Phase 00 không tạo topic progress và không chặn Phase 1: nếu baseline sẵn sàng, 06.01.01 bắt đầu ngay sau. Kết quả baseline lưu ở kho riêng. Các topic 06.06.01, 06.06.02, 06.01.07 vẫn có session đầy đủ ở phase tương ứng sau khi được đăng ký.

**Phase 1 và 2** là hai ưu tiên kỹ thuật chính. Phase 1 đi trước vì đây là chỗ đúng/sai về con số được quyết định, và nó nối thẳng với 03.03.01 ở Track A. Phase 2 đi ngay sau vì metric spec cần semantic aggregation rule làm nền. Phân biệt "measure" (06.01) và "metric" (06.02) chỉ rõ khi đã học xong 06.01.05. 06.01.07 được học đầy đủ ở cuối Phase 1, khi người học đã có đủ chất liệu để so sánh kiến trúc.

**Phase 3** không còn là nơi lần đầu gặp test và version control. Nó chỉ chứa 06.05.05 (Core, vì quyết định thay đổi metric là năng lực lãnh đạo) và các topic Ext về kiến trúc test và CI.

**Phase 4** để sau không phải vì kém quan trọng. Dashboard và adoption phụ thuộc vào việc số đúng và có định nghĩa. Phase 00 đã gieo product thinking từ đầu, nên Phase 4 có thể chạy xen với Phase 2 nếu owner muốn.

Topic Ext học theo nhu cầu, sau khi Core của nhóm tương ứng có tiến độ. 06.04.05 (Ext\*) được mở đầu tiên.

### 4.2 Engineering practices xuyên suốt

Test, docs và version control là thói quen làm việc, không phải một chương học riêng. Từ topic đầu tiên, mọi bài tập có deliverable kỹ thuật đều phải đạt "definition of done" sau:

| Thực hành hằng ngày | Áp dụng từ | Ví dụ trong bài tập |
|---|---|---|
| Deliverable nằm trong version control, commit có mô tả | 06.01.01 | Logical model của E1 là file text (YAML/Markdown) trong repo luyện tập, không chỉ là ảnh chụp |
| Mỗi quyết định thiết kế có ghi chú ngắn: lựa chọn, lý do, trade-off | 06.01.01 | Logical grain statement kèm lý do |
| Có test tối thiểu cho thứ vừa làm | 06.01.02 | Grain uniqueness; query mẫu + kết quả kỳ vọng cho semantic model; test bẫy fan-out ở E3 |
| Metric có spec trước khi có công thức | 06.02.01 | Spec theo template, sống cùng code |
| Thay đổi định nghĩa có impact note | 06.02.04 | Ghi downstream bị ảnh hưởng khi đổi một metric |

Phân biệt rõ hai tầng:

- **Thực hành hằng ngày** (bảng trên): bắt buộc trong mọi topic liên quan, không cần session riêng, được xem là một phần của tiêu chí đánh giá Practical Skill của topic đó.
- **Học chuyên sâu** (06.05.02 Testing Architecture, 06.05.04 phần nâng cao, 06.05.06 CI): thiết kế chiến lược test cho cả hệ thống, tự động hóa, data diff. Là Ext, mở khi baseline hoặc dự án cho thấy cần.

Bài E7 vẫn được ưu tiên: nó vừa là bằng chứng cho thực hành hằng ngày, vừa là bài test-out cho 06.05.02. Người học có nền data engineering nên có thể đạt E7 mà không cần học lại phần cơ bản.

## 5. Prerequisites

Ba loại, theo quy tắc:

- **Required**: thiếu thì không học được topic này một cách có nghĩa, và không thể bù bằng một đoạn giải thích ngắn. Chỉ là topic trong Domain 06 hoặc kiến thức mà buổi baseline có thể xác nhận. Một lesson Domain 03 chưa được viết không bao giờ là Required.
- **Recommended**: nên có trước; nếu chưa có, lesson 06 thêm phần bridging tối thiểu và link sang topic canonical, kèm một câu hỏi kiểm tra trong buổi học.
- **Related**: kiến thức liên quan để đọc thêm hoặc để hiểu ranh giới; không ảnh hưởng thứ tự.

Topic Domain 03 chưa có lesson được ghi `(pending)`. Kinh nghiệm nghề không tự động được coi là đã đạt prerequisite; nếu cần, buổi baseline kiểm tra nhanh.

| Topic | Required | Recommended | Related |
|---|---|---|---|
| 06.01.01 | (không có) | 03.03.01 | 03.03.02 (pending, bridging trong lesson), 03.05 |
| 06.01.02 | 06.01.01 | 03.03.01 | 03.03.02 (pending) |
| 06.01.03 | 06.01.02 | 03.06 | 03.03.05 (pending) |
| 06.01.04 | 06.01.02 | 03.03.03 (pending), 03.04 | 03.03.01 (phần fan-out) |
| 06.01.05 | 06.01.02 | 03.03.05 (pending), 03.03.01 (phần aggregation) | 01.04 |
| 06.01.06 | 06.01.04 | 03.03.04 (pending) | 06.01.05 |
| 06.01.07 | 06.01.01 (overview ở Phase 00 không cần) | 06.01.03–06.01.06 | 08.05, 06.02.05 |
| 06.02.01 | 06.01.05 | 02.01 | 01.04, 01.05 |
| 06.02.02 | 06.02.01 | | 03.04 (snapshot, SCD) |
| 06.02.03 | 06.02.01 | 02.05, 01.04 | |
| 06.02.04 | 06.02.02 | 07.02 | 01.04 |
| 06.02.05 | 06.02.01 | 06.01.07 | 08.03 |
| 06.02.06 | 06.02.03 | 09.05 | 02.02 |
| 06.03.01 | | 06.06.02 | 02.07 |
| 06.03.02 | 06.03.01 | 06.02.01 | 06.03.03 |
| 06.03.03 | | 06.03.01 | |
| 06.03.04 | 06.01.02 | 06.01.06 | |
| 06.03.05 | 06.01.05 | 06.02.02 | 01.05 |
| 06.03.06 | 06.01.03 | 03.06, 05.02 | |
| 06.04.01 | 06.01.01 | | 09.07 |
| 06.04.02 | 06.01.01 | 07.03 | 07.06 |
| 06.04.03 | 06.01.04 | 07.05 | 07.01 |
| 06.04.04 | 06.04.01 | 06.02.04 | |
| 06.04.05 | 06.01.07, 06.02.01 | 08.05 | 08.07 |
| 06.05.01 | | 04.02, 03.03.01 | |
| 06.05.02 | | 06.01.05, 07.02 | 06.05.01 |
| 06.05.03 | | 07.03 | 06.05.01 |
| 06.05.04 | | 08.03 | |
| 06.05.05 | 06.02.01 | 06.05.04 | 07.07 |
| 06.05.06 | 06.05.02 | 06.05.04, 08.03 | |
| 06.06.01 | | | 03.05 |
| 06.06.02 | | 02.01 | 09.04 |
| 06.06.03 | 06.06.02 | 04.01, 07.06 | |
| 06.06.04 | 06.06.02 | | |
| 06.06.05 | 06.06.04 | 09.06 | |
| 06.06.06 | 06.06.05 | 07.07, 09.05 | |

Sửa lỗi của v0.1: 06.01.01 từng ghi 03.03.02 (chưa có lesson) là prerequisite trong khi lại nói có thể bắt đầu ngay. Bản này chuyển 03.03.02 sang Related và giải thích tối thiểu fact/dimension ngay trong lesson 06.01.01.

## 6. Cross-domain ownership và map

### 6.1 Quyết định ranh giới

Các ranh giới dưới đây do Domain 03 lead đề xuất trong review PR #3 và được ghi lại ở đây để owner duyệt cùng proposal. Chúng chưa sửa [bảng canonical boundaries](../../framework/multi-agent-collaboration.md); nếu owner muốn đưa vào framework, cần một framework PR riêng.

| Chủ đề | Domain 03 sở hữu | Domain 06 sở hữu |
|---|---|---|
| Grain | Stored fact grain (physical/business grain) | Logical grain |
| Dimensional design | Fact, dimension, star schema, conformed dimension | Cách expose dimension và relationship trong semantic model |
| Aggregation | Measure additivity ở mức fact | Semantic aggregation rule, query resolution |
| Aggregate | Physical aggregate design | Aggregate navigation |
| Metric | (không) | Business metric implementation |
| Specification | Fact specification khai báo physical/business grain | Semantic model specification khai báo logical grain và tham chiếu fact design tương ứng |

Aggregate design cần phối hợp giữa hai domain: 03 quyết định lưu aggregate nào, 06 quyết định khai báo và điều hướng tới nó thế nào, và cả hai cùng xác nhận query nào được phép trúng aggregate.

Với các domain khác:

- **AI**: Domain 06 sở hữu semantic contract cho AI consumption. Domain 08 sở hữu AI application implementation, query generation, guardrail và AI evaluation.
- **Regulatory reporting**: định nghĩa nghiệp vụ theo quy định thuộc Domain 01 (01.05). Triển khai report và correctness thuộc Domain 06 (06.03.05). Hai domain có nội dung bổ trợ, không trùng.

Nguyên tắc chung: lesson 06 tham chiếu kiến thức canonical thay vì viết lại cả bài.

### 6.2 Cross-domain map

| Concept | Canonical home | Góc nhìn của 06 | Trạng thái |
|---|---|---|---|
| Grain | 03.03.01 | 06.01.02 logical grain, chọn nguồn | Đã thống nhất (6.1) |
| Fact additivity | 03.03.05 | 06.01.05 semantic aggregation rule, 06.02 công thức metric | Đã thống nhất (6.1) |
| Conformed dimension | 03.03.04 | 06.01.06 drill-across | Mở: semantic layer xử lý thế nào khi dimension chỉ conform một phần |
| Aggregate table | 03.06 | 06.01.03 aggregate navigation | Đã thống nhất: phối hợp (6.1) |
| KPI tài chính (NIM, CASA, NPL) | 01.04 | 06.02.01 metric spec | 01 định nghĩa nghiệp vụ, 06 định nghĩa tính toán |
| Regulatory definitions | 01.05 | 06.03.05 triển khai và correctness | Đã thống nhất (6.1) |
| Decomposition | 02.05 | 06.02.03 metric tree như tài sản tái sử dụng | |
| Row-level security | 07.05 | 06.04.03 thực thi ở lớp tiêu thụ | |
| Lineage, glossary | 07.03 | 06.05.03, 06.04.02 | |
| Freshness, SLA | 07.06 | 06.04.02 trust signal, 06.06.03 | |
| Release, deprecation | 07.07 | 06.05.05, 06.06.06 | |
| LLM, evaluation | 08.05, 08.07 | 06.04.05, 06.01.07 semantic contract | Đã thống nhất (6.1) |
| Data mesh | 03.05 | 06.06.01 | |
| ROI, business case | 09.06 | 06.06.05 phần nâng cao | |

## 7. Bài tập thực hành và bằng chứng năng lực

Toàn bộ bài tập dùng chung một case giả lập để kiến thức nối được với nhau và với bài tập mart tín dụng trong lesson [03.03.01](../03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md). Domain 06 xây tiếp lên trên kết quả của mart đó, không sửa nó.

**Case chung: Ngân hàng giả lập "NH Phương Nam".** Retail lending và deposits. Fact giả lập: giải ngân (transaction), thu nợ (transaction), dư nợ cuối ngày (periodic snapshot), số dư tiền gửi cuối ngày (periodic snapshot), hồ sơ vay (accumulating snapshot). Dimension: date, customer, product, branch (hierarchy vùng → chi nhánh → phòng giao dịch), officer (có lịch sử phân công), currency. Metric: dư nợ cuối kỳ, dư nợ bình quân, doanh số giải ngân, NPL ratio, CASA ratio, NIM rút gọn, lead time hồ sơ.

Cột Ưu tiên: **P** là bài ưu tiên theo review của owner (E1, E3, E4, E5, E6, E7, E12). Các bài còn lại làm khi học topic tương ứng.

| # | Ưu tiên | Gắn với | Bài tập | Deliverable | Tiêu chí đánh giá |
|---|---|---|---|---|---|
| E1 | P | 06.01.01–02 | Vẽ logical model cho 5 fact trên, tách rõ physical / logical / presentation; ghi phần nào là nguyên lý chung, phần nào là cách làm riêng của Oracle Analytics | Logical model dạng text trong version control, logical grain statement từng logical fact, ghi chú quyết định | Logical grain đúng; không lộ chi tiết vật lý lên presentation; tách được L-U / L-T; lý do có trade-off |
| E2 | | 06.01.03 | Thêm aggregate tháng × chi nhánh cho dư nợ; khai báo nguồn và level of content | Cấu hình logical (mô tả trung lập), 3 query mẫu và nguồn được chọn | Nêu đúng query nào trúng aggregate, query nào phải xuống chi tiết, và một case aggregate trả số sai |
| E3 | P | 06.01.04–06 | Bộ 6 câu hỏi nghiệp vụ gài bẫy: fan trap, chasm trap, dư nợ cộng theo ngày, NPL bình quân sai, distinct count khách hàng qua nhiều sản phẩm, drill-across giải ngân và thu nợ | SQL kỳ vọng hoặc mô tả query, kết quả số học với dữ liệu nhỏ cho sẵn, test bắt từng bẫy | Phát hiện đủ bẫy; giải thích được vì sao sai chứ không chỉ sửa; có test |
| E4 | P | 06.02.01–02 | Viết metric spec cho NPL ratio, CASA ratio, dư nợ bình quân | 3 spec theo template đề xuất | Đủ trường; time semantics rõ; tách định nghĩa nghiệp vụ (01) khỏi định nghĩa tính toán (06); nêu limitation |
| E5 | P | 06.02.03 | Dựng metric tree cho NII; phân rã biến động NII tháng này so với tháng trước thành volume effect, rate effect, mix effect | Tree, bảng số giả lập, diễn giải | Phân rã cộng khớp tổng; nêu giả định và phần dư |
| E6 | P | 06.02.04 | Hai báo cáo NPL lệch 0,3 điểm %. Cho sẵn định nghĩa và dữ liệu của cả hai. Tìm nguyên nhân | Biên bản đối soát | Tìm đủ nguồn chênh (cutoff, nợ đã xử lý rủi ro, quy đổi ngoại tệ); đề xuất định nghĩa chuẩn |
| E7 | P | Thực hành xuyên suốt, test-out 06.05.02 | Viết test suite cho mart + semantic model: grain, referential, reconciliation, metric regression | Danh sách test, ngưỡng, nơi chạy trong CI | Bắt được lỗi E3 nếu có ai tái tạo; test không trùng lặp vô ích |
| E8 | | 06.05.05 | Đổi định nghĩa "dư nợ" để loại trừ nợ đã bán. Phân tích impact | Impact analysis, kế hoạch release và thông báo | Liệt kê đủ downstream; có phương án chuyển tiếp |
| E9 | | 06.03.01–03 | Một dashboard giả lập 14 chart cho giám đốc chi nhánh. Thiết kế lại cho hai đối tượng: giám đốc chi nhánh và giám đốc khối | Wireframe, lý do chọn chart, drill path | Mỗi chart gắn với một quyết định; encoding hợp lý; có context |
| E10 | | 06.04.01, 06.04.03 | Thiết kế self-service cho RM: thấy khách hàng của mình, trưởng phòng thấy cả phòng | Mô hình quyền, quy trình sandbox → certified, test case cho security filter | Không rò dữ liệu khi đổi hierarchy; có promotion criteria |
| E11 | | 06.04.05 | Viết semantic contract cho NL query trên model của E1, kèm 20 golden questions tiếng Việt | Contract (metric, relationship, mô tả, ràng buộc), câu hỏi và đáp án kỳ vọng, phân loại failure mode do contract | Có câu bẫy time filter, join, metric không tồn tại; phần evaluation pipeline thuộc 08 |
| E12 | P | 06.06.02–05 | Product canvas cho "Credit portfolio monitoring" | Persona, quyết định, metric, SLA, adoption metric, value hypothesis, sunset criteria | Map được quyết định → metric; adoption đo được; value statement trung thực |

**Capstone** (sau Phase 4): ghép E1, E4, E7, E9, E12 thành một data product hoàn chỉnh trên case NH Phương Nam, kèm một design review có trade-off.

Capstone và các bài tập chủ yếu là bằng chứng cho hai trục **Knowledge** và **Practical Skill**. Chúng không đủ để đánh giá **Ownership** và **Impact**: hai trục này cần bằng chứng từ công việc thật (quyết định đã đưa ra, phạm vi trách nhiệm, kết quả có kiểm chứng), được người học cung cấp và lưu ở kho riêng. Thiếu bằng chứng thì trục đó giữ `null`, đúng [rubric](../../framework/assessment-rubric.md).

Mọi lời giải và dữ liệu đều giả lập. Không dùng tên hệ thống, schema hay số liệu thật. Mọi hồ sơ đánh giá cá nhân, kể cả level đề xuất, nằm ở kho riêng.

## 8. Giả thuyết về khoảng trống năng lực (chưa phải đánh giá)

Các dòng dưới đây là giả thuyết để kiểm chứng trong baseline, không phải nhận định về người học. Theo rubric, tất cả trục hiện là `null`.

Người có nhiều năm làm BI/data engineering trên một nền tảng cụ thể thường có kỹ năng thực tế mạnh, nhưng hay gặp các khoảng trống sau:

1. Diễn đạt nguyên lý độc lập công cụ. Biết cấu hình LTS, nhưng khó giải thích vì sao aggregate navigation đúng hay sai bằng ngôn ngữ chung (lý do của mô hình ba lớp ở mục 2).
2. Metric tree và toán phân rã (mix/rate effect), vì phần này thường do phòng tài chính làm.
3. Test có hệ thống cho semantic layer, khác với test cho pipeline.
4. Perception và visualization có cơ sở lý thuyết, thay vì theo kinh nghiệm.
5. Product thinking và leadership: chọn KPI, quyết định thay đổi metric, đo adoption và giá trị, quyết định khai tử report.
6. Semantic contract cho AI consumption, nơi kinh nghiệm AI engineering có thể thành lợi thế khác biệt.

## 9. Câu hỏi baseline

Dùng trong Phase 00. Người học trả lời trong conversation. Câu trả lời không commit vào repo public; nếu cần lưu, lưu ở kho riêng.

1. Bạn đã thiết kế semantic model ở mức nào: dùng model có sẵn, sửa, hay tự thiết kế từ đầu một subject area? Trên bao nhiêu nền tảng?
2. Hãy mô tả bằng lời (không cần tên công cụ) cách semantic layer chọn nguồn khi có cả bảng chi tiết và bảng aggregate.
3. Bạn đã gặp lỗi số liệu nào do join hoặc aggregation trong semantic layer? Bạn phát hiện bằng cách nào?
4. Ở đơn vị của bạn, khi hai báo cáo lệch nhau về một KPI, ai quyết định số nào đúng? Có metric spec viết ra không?
5. Semantic model và report của bạn có nằm trong version control và có test tự động không?
6. Bạn có đo việc dashboard được dùng hay không, và đã từng khai tử report nào chưa?
7. Bạn đã thử cho LLM truy vấn dữ liệu qua semantic layer hoặc metadata chưa? Kết quả ra sao?

Phân biệt khi ghi nhận: câu trả lời là learner-reported claim, không phải demonstrated evidence.

## 10. Topic đầu tiên và kế hoạch đăng ký

**Topic đầu tiên: 06.01.01 Physical vs Logical Model**, bắt đầu ngay sau Phase 00.

Lý do:

- Mọi topic khác trong 06.01 dựa trên nó. Nếu tách logical/physical chưa rõ ở mức nguyên lý thì logical grain, LTS hay aggregation rule đều chỉ là "cách cấu hình".
- Đây là chỗ mục tiêu của người học (hệ thống hóa kinh nghiệm, rút ra nguyên lý chuyển giao được) tạo nhiều giá trị nhất. Kinh nghiệm với mô hình 3 lớp của Oracle Analytics được tách thành L-U / L-P / L-T, rồi đối chiếu với semantic layer kiểu code-first.
- Không có Required prerequisite. 03.03.01 (đã có lesson) là Recommended; fact/dimension được bridging ngay trong bài.
- Buổi học này cũng đóng vai trò chẩn đoán cho cả 06.01, có lồng vài câu bẫy aggregation và join. Nếu người học đã vững ở mức giải thích được trade-off, topic tiếp theo nhảy sang 06.01.05 Measure Aggregation Semantics.

**Kế hoạch đăng ký theo đợt** (mỗi đợt một framework PR, owner duyệt):

1. Đợt 1: 06.01.01 (và có thể cả 06.01.02–06.01.07 nếu owner muốn đăng ký trọn group 06.01 một lần), cùng `templates/metric-spec.md` và `templates/semantic-model-spec.md`.
2. Các đợt sau: đăng ký topic khi chuẩn bị học tới, không đăng ký trước cả 36.

## 11. Câu hỏi còn mở và điểm cần owner xác nhận

Đã được owner trả lời trong review (không còn mở): cấu trúc ID `06.GG.TT`; giữ 36 topic; đăng ký theo đợt; 06.04.05 là Ext với strategic priority; dùng Oracle Analytics sau phần nguyên lý trung lập; regulatory reporting có nội dung bổ trợ giữa 01 và 06.

Còn mở:

1. Số Core tăng từ 21 lên 22. Bốn topic lên Core vì liên quan lãnh đạo (06.01.07, 06.02.06, 06.05.05, 06.06.05), ba topic 06.05 xuống Ext vì phần hằng ngày đã thành thực hành xuyên suốt. Nếu owner muốn giữ đúng 21, phương án là để 06.01.06 Drill-across xuống Ext và dạy phần tối thiểu của nó trong 06.01.04.
2. Đợt đăng ký đầu tiên: chỉ 06.01.01, hay cả 7 topic của 06.01?
3. Ranh giới mục 6.1 có nên đưa vào bảng canonical boundaries của framework (qua framework PR riêng) không, hay chỉ giữ trong proposal này?
4. Còn một điểm phối hợp với Domain 03: semantic layer xử lý dimension chỉ conform một phần thế nào. Đề xuất ghi lại như câu hỏi mở cho đến khi 03.03.04 có lesson.
5. Nền tảng đối chiếu ngoài Oracle Analytics: bản này dùng dbt Semantic Layer, LookML, Power BI và Cube làm ví dụ. Owner có muốn ưu tiên nền tảng nào không?

## 12. Nguồn tham khảo dự kiến

Các nguồn dưới đây là định hướng cho lesson sau này. Cần kiểm chứng bản và link trước khi trích dẫn, đúng tinh thần [bibliography](../../references/bibliography.md).

- Ralph Kimball, Margy Ross, *The Data Warehouse Toolkit*, 3rd ed. (aggregate navigation, drill-across, additivity).
- Tài liệu chính thức của Oracle Analytics về semantic model (Physical, Business Model and Mapping, Presentation layer; Logical Table Source; aggregate persistence).
- Tài liệu chính thức về các semantic layer khác (dbt Semantic Layer/MetricFlow, LookML, Power BI semantic model, Cube) để đối chiếu, không coi là chuẩn.
- Stephen Few, *Information Dashboard Design*; Edward Tufte, *The Visual Display of Quantitative Information*; Cleveland & McGill (1984) về độ chính xác của graphical perception.
- Zhamak Dehghani, *Data Mesh* (khái niệm data product).
- Tài liệu cộng đồng analytics engineering về testing, version control và metric layer.

## 13. Lịch sử thay đổi

### v0.2 (2026-12-06), theo review của owner và Domain 03 lead

- Thêm Phase 00 Product & Semantic Orientation (baseline, 06.06.01/02 mức định hướng, overview 06.01.07). Phase 1 và 2 vẫn là ưu tiên kỹ thuật chính.
- Thêm mục 4.2: test, docs, version control là thực hành hằng ngày từ topic đầu tiên; tách khỏi học chuyên sâu (Testing Architecture, CI).
- Đổi Core/Ext: 06.01.07, 06.02.06, 06.05.05, 06.06.05 lên Core ở phần nền tảng (phần nâng cao ghi là Ext); 06.05.01, 06.05.02, 06.05.04 xuống Ext; 06.03.05 giữ Ext; 06.04.05 là Ext với strategic priority. Đổi tên 06.05.02 thành Testing Architecture for Analytics.
- Tách prerequisites thành Required / Recommended / Related; sửa mâu thuẫn ở 06.01.01.
- Thêm mục 2: ba lớp L-U / L-P / L-T, Oracle Analytics là tham chiếu chính, bảng mapping khởi đầu.
- Thêm mục 6.1 ghi các quyết định ranh giới với Domain 03, 08 và 01; điều chỉnh 06.04.05 và E11 theo ranh giới semantic contract (06) và AI implementation/evaluation (08).
- Đánh dấu bài tập ưu tiên E1, E3, E4, E5, E6, E7, E12; làm rõ Capstone là bằng chứng cho Knowledge và Practical Skill, Ownership và Impact cần bằng chứng thật lưu ở kho riêng.
- Thêm trust signal vào 06.04.02.

### v0.1 (2026-12-06)

Bản discovery đầu tiên: ranh giới 6 group, 36 topic, 4 phase, prerequisites, cross-domain map, 12 bài tập, topic đầu tiên đề xuất.
