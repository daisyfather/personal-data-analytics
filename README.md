# Personal Data & Analytics Body of Knowledge (PDA-BoK)

> Muốn trở thành một chuyên gia có chiều sâu về dữ liệu, hiểu kinh doanh, có tư duy phân tích và có khả năng dẫn dắt tổ chức, thì cần sở hữu hệ thống kiến thức và năng lực nào?

Một hệ thống học tập, quản lý kiến thức và đánh giá năng lực có version control, độc lập với AI Agent và conversation. Framework v0.2: 9 domains, 59 knowledge groups.

## Start here

1. [AGENTS.md](AGENTS.md) — hợp đồng làm việc cho mọi Agent.
2. [Vision](framework/vision.md) và [Principles](framework/principles.md).
3. [Taxonomy](framework/taxonomy.yaml) và [Mindmap](framework/mindmap.md).
4. [Assessment rubric](framework/assessment-rubric.md).
5. [Knowledge mastery standard](framework/knowledge-mastery.md) and [Vietnamese banking case guide](framework/banking-context.md) — required for all mentors and topics; Embedded Business Learning reinforces Domain 01 across all domains without changing its assessment automatically.
6. [Knowledge Management](framework/knowledge-management.md) và [Git Branching Rules](framework/git-branching-rules.md) — chuẩn đầu ra và quy tắc nhánh cho mọi agent.
7. [Roadmap](learning/roadmap.md) và [Learning protocol](learning/session-protocol.md).
8. Pilot: [03.03.01 Grain & Business Process](knowledge/03-data-architecture-modeling/03-dimensional-modeling/01-grain-business-process.md).

## Data ownership

Taxonomy định nghĩa ID; knowledge lưu bài học; learning/progress lưu tiến trình theo topic; assessment/topics lưu đánh giá theo topic; sessions lưu handoff bất biến; clarifications lưu câu hỏi lâu dài chưa tích hợp vào bài chuẩn. Review sheets và handbooks là tổng hợp dẫn chiếu, không phải nguồn định nghĩa thứ hai. Không lưu cùng một trạng thái chính thức ở nhiều nơi. Main là bản đã duyệt; làm việc trên branch và PR.

Repo công khai: chỉ kiến thức tổng quát, ví dụ giả lập, template. Không commit hồ sơ cá nhân, code/tài liệu nội bộ, tên hệ thống, credentials, dữ liệu khách hàng hoặc minh chứng nhạy cảm. Dùng kho riêng do người học kiểm soát cho minh chứng thật. Không chuyển dữ liệu ngân hàng sang kho cá nhân nếu chưa được phép.

## Structure

- framework/ — vision, principles, taxonomy, rubric, knowledge mastery, banking context, knowledge management and branching rules
- knowledge/ — 9 lĩnh vực
- learning/ — roadmap, protocol, progress, sessions, clarifications
- assessment/ — rubric implementation, topic records
- experience/ — hướng dẫn lưu minh chứng an toàn
- portfolio/ — hướng dẫn
- templates/ — chuẩn đầu ra
- references/ — tài liệu tham khảo

Framework là v0.2; bootstrap repo chưa phải release hoàn chỉnh.

## Multi-agent learning

Domain lead ownership, topic-based sessions. See [agent assignments](framework/agent-assignments.yaml), [learning tracks](learning/tracks.yaml), and [collaboration rules](framework/multi-agent-collaboration.md).

- ChatGPT: Domain 03 — continue the existing Grain pilot.
- Claude: Domain 06 — resume from current registered topics using [onboarding brief](knowledge/06-analytics-data-products/domain-agent-brief.md) and [CLAUDE.md](CLAUDE.md).
- Domains 02 and 09: planned, not yet active.

All agents are replaceable. Read the latest merged state; one topic per session; no automatic merge.
