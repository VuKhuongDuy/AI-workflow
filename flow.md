1) Trước hết: phân loại document theo SCOPE, không chỉ theo LOẠI
Cùng một tên gọi ("doc tính năng") nhưng ở cấp khác nhau thì ý nghĩa khác. Bạn nên phân theo 3 trục:

Scope	Thuộc về	Ví dụ
System-wide	Cả program	System overview, High-level architecture, Top-level ADR, Portfolio roadmap
Cross-service	Contract giữa N service	Integration contract, Event schema, Shared DB doc, API gateway doc
Service-level	1 microservice	Service detail, Module doc, Service ADR, Service runbook, Service tasks
Feature-level	1 feature (có thể spans nhiều service)	Feature spec, Use case, User story, Acceptance criteria
Immutable history	Không phụ thuộc scope	ADR, Incident post-mortem, Changelog
→ Hiểu điều này để quyết định doc đó sống ở đâu (repo service? repo platform? repo contracts?) và ai là owner.

2) Flow chuyên nghiệp từ khách hàng → agent code
Tôi mô tả 7 giai đoạn. Mỗi giai đoạn có: Actor → Input → Activity → Output.

Giai đoạn 1 — Discovery (Business intake)
Actor: BA, Product Owner, Stakeholder
Input: Conversation với khách hàng, biên bản họp, market research, constraint nghiệp vụ
Activity: Phỏng vấn, phân tích pain point, xác định giá trị
Output:
Business Requirements Document (BRD) — vấn đề, mục tiêu, success metrics
Domain glossary — thuật ngữ nghiệp vụ chuẩn
Stakeholder map — ai quyết, ai dùng, ai ảnh hưởng
Giai đoạn 2 — Product Definition
Actor: Product + BA + UX
Input: BRD, glossary
Activity: Break vấn đề thành feature, ưu tiên, wireframe
Output:
Feature Specification Doc (theo feature, không theo service) — user story, acceptance criteria, edge case, wireframe
Product roadmap — thứ tự triển khai
Non-Functional Requirements (NFR) — SLA, scale, compliance, security
Đây là input chính cho tech lead. Feature spec ở đây không nói đến tech, chỉ nói cái gì cần làm.

Giai đoạn 3 — System Architecture (Tech Lead vào cuộc)
Actor: Tech Lead / Solution Architect
Input: Feature specs + NFR + constraint hiện có (legacy, budget, team skill)
Activity: Quyết stack, chia service, thiết kế high-level
Output:
System Overview Document — bức tranh tổng, C4 level 1-2, domain boundaries
Service Catalog (draft) — list microservice cần có, mỗi cái 1 dòng mục đích
Top-level ADRs — vì sao chọn event-driven, vì sao Postgres, vì sao Kubernetes…
Stack decision doc — ngôn ngữ, framework, infra
Cross-cutting concerns doc — auth strategy, logging, monitoring chuẩn chung
Quy tắc vàng: mọi quyết định "không thể đảo ngược dễ dàng" phải có 1 ADR. ADR là immutable — sai thì supersede bằng ADR mới, không edit.

Giai đoạn 4 — Service & Integration Design
Actor: Tech Lead + Senior Dev mỗi service
Input: System overview, service catalog, feature specs
Activity: Thiết kế chi tiết từng service, contract giữa các service, schema DB
Output (cho mỗi service):
Microservice Detail Doc — module, responsibility, internal flow
API Contract (OpenAPI/Proto) — bắt buộc, máy đọc được
Database Schema Doc — ERD, migration strategy
Service-level ADRs
Output (cross-service):
Integration Document — ai gọi ai, protocol (HTTP/gRPC/Kafka), retry/timeout/idempotency
Event Catalog — tất cả event, schema, producer, consumer
Shared Data Contracts — nếu có DB dùng chung (nên tránh)
Integration doc là contract hai chiều. Quy ước: producer owns the contract. Service phát event là người định nghĩa schema event đó.

Giai đoạn 5 — Task Breakdown
Actor: Tech Lead + Dev Lead mỗi service
Input: Microservice detail doc, API contract, feature spec
Activity: Break thành epic → story → task, xác định dependency giữa task
Output:
Task list mỗi service — mỗi task có: mô tả, acceptance criteria, estimate, dependency, doc link
Dependency map — task A ở service X phải xong trước task B ở service Y
Sprint plan — task nào cycle nào
Đây là ranh giới giữa "design" và "build". Task phải đủ rõ để 1 dev (hoặc 1 agent) làm độc lập mà không cần hỏi lại.

Giai đoạn 6 — Implementation (Dev / Agent)
Actor: Developer hoặc AI Agent
Input: 1 task cụ thể + microservice doc + API contract + DB schema
Activity: Code, test, tự-review
Output:
Code + tests
Update microservice doc nếu module thay đổi
Update API contract nếu API thay đổi (qua PR)
New ADR nếu quyết định kỹ thuật non-trivial phát sinh
Task completion note — đã làm gì, lệch gì so với plan, caveat
Quy tắc: code không đi kèm doc update thì PR không được merge. Đây là cách duy nhất để doc không tụt lại so với code.

Giai đoạn 7 — Integration, Deploy & Feedback
Actor: QA, SRE, Tech Lead
Input: Tất cả service doc, integration doc
Output:
Integration test report
Runbook mỗi service (cập nhật)
Deployment guide
Incident post-mortem (nếu có sự cố) → có thể đẻ ra ADR mới
3) Bảng tổng hợp input/output
Stage	Actor	Input chính	Output chính	Scope
1. Discovery	BA	Customer talk	BRD, Glossary	System
2. Product	Product	BRD	Feature Spec, NFR, Roadmap	Feature
3. Architecture	Tech Lead	Feature Spec + NFR	System Overview, Service Catalog, Top ADRs	System
4a. Service Design	Tech Lead	System Overview	Service Doc, API Contract, DB Doc, Service ADRs	Service
4b. Integration Design	Tech Lead	Service Catalog	Integration Doc, Event Catalog	Cross-service
5. Task Breakdown	Tech Lead	Service Doc	Task list, Dependency map	Service
6. Implementation	Dev/Agent	Task + Service Doc	Code, Doc updates, New ADRs	Service
7. Deploy	SRE	All docs	Runbook, Post-mortem	System
4) Nguyên tắc phải chốt trong team
Canonical source rule — mỗi loại doc có đúng 1 nơi canonical. Ví dụ: service doc → repo service, integration doc → repo producer, system overview → repo platform.
Docs-as-code — doc ở trong repo, đi qua PR review y như code.
Living vs Immutable — service doc là living (update tiếp tục); ADR là immutable (supersede, không edit).
Doc precedes code — feature spec, API contract phải có trước khi code. ADR có thể sau nếu quyết định phát sinh khi code.
Link thay vì copy — integration doc link tới API contract của producer, đừng copy schema vào nhiều chỗ.
Mỗi doc có owner — frontmatter bắt buộc field owner.
Diff-friendly format — Markdown + YAML frontmatter. Tránh Word, Confluence rich-text, Google Docs cho nội dung kỹ thuật.
5) Map về Project-Monitor MVP 1
Với flow trên, Project-Monitor MVP 1 chỉ cần tập trung Stage 4a + 6 — tức là đọc service doc và show trạng thái. Cụ thể:

Project-Monitor cần	Đọc từ doc nào	Hiển thị gì
Service overview	docs/service.md frontmatter + ## Overview	Card service, badge status
Module list	## Modules trong service doc	List module + status mỗi module
Feature + progress	H4 dưới mỗi module + status enum	Progress bar "5 done / 2 in-progress / 1 blocked"
Integration (MVP 2)	## Integrations hoặc integration.md ở repo platform	Dependency graph
ADR list (MVP 2)	docs/adr/*.md	Timeline quyết định
Task status (MVP 3)	docs/tasks/*.md hoặc link sang Jira/Linear	Sprint board
6) Khuyến nghị cụ thể cho bạn
MVP 1 chỉ chuẩn hóa 1 loại duy nhất: Service Doc (cái ta đã thảo luận ở câu trước). Đừng cố chuẩn hóa cả 7 loại ngay.
MVP 2: thêm Integration Doc + ADR index.
MVP 3: thêm Feature Spec (cross-service) + Task tracking.
Không tự build Feature Spec / Task system — integrate Jira/Linear/Notion, chỉ đọc qua API. Bạn sẽ chết nếu tự làm luôn cả task tracker.
7) Câu cần bạn chốt tiếp
Team bạn hiện đang dùng gì để viết feature spec, task? (Jira/Linear/Notion/Confluence?) — để biết MVP 3 integrate ở đâu.
ADR hiện có đang viết không? Viết ở đâu?
Service doc bạn đã chốt "1 file" ở câu trước — giờ có muốn mở rộng cho phép docs/adr/, docs/integration.md từ MVP 1 luôn không, hay để MVP 2?
Cho tôi biết để tôi viết template + parser spec ở bước tiếp theo.