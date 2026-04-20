# System Design Primer - Bản Production-Ready Hiện Đại

Mục tiêu của tài liệu này là map các section chính trong repo `donnemartin/system-design-primer` sang các khái niệm còn thiếu nếu muốn nâng từ interview-style lên production-ready hiện đại.

Tài liệu này không phủ định giá trị của repo gốc.
Ngược lại, nó xem repo gốc là lớp nền rất tốt, nhưng cần được bổ sung các lớp sau:
- operational reality
- data correctness dưới tải và failure
- observability
- security thực chiến
- rollout và migration
- cost awareness

---

## 1. Cách đọc tài liệu này

Mỗi section bên dưới có 5 phần:
1. Repo gốc dạy gì
2. Repo gốc mạnh ở đâu
3. Repo gốc còn thiếu gì
4. Khái niệm hiện đại cần map thêm
5. Câu hỏi production review nên hỏi thêm

---

## 2. Executive summary

### Repo gốc rất mạnh ở:
- tư duy trade-off nền tảng
- tổ chức curriculum cho người học
- khung trả lời system design interview
- các pattern cơ bản như cache, queue, replication, sharding, LB, CDN
- bài tập mẫu có structure tốt

### Repo gốc còn thiếu khá nhiều ở:
- SLO/SLI/error budgets
- observability by design
- idempotency, retries, delivery semantics
- schema evolution và migration strategy
- contract evolution giữa services
- rollout/rollback/canary
- incident response và runbooks
- cost controls và capacity guardrails
- security và abuse prevention theo production standards
- multi-region, disaster recovery, blast radius isolation

### Kết luận ngắn
- Repo gốc = foundation curriculum tốt.
- Bản production-ready = foundation + operations + correctness + reliability + cost + security.

---

## 3. Map theo từng section chính

## 3.1 How to approach a system design interview question

### Repo gốc dạy gì
- bắt đầu từ use cases, constraints, assumptions
- high-level design trước, core components sau
- cuối cùng mới scale

### Điểm mạnh
- rất tốt cho việc chống nhảy cóc vào giải pháp
- tạo được skeleton để trả lời phỏng vấn
- buộc người học nghĩ theo flow thay vì nói theo keyword

### Còn thiếu gì
- chưa ép người học khai báo SLO/SLI
- chưa ép người học nghĩ về failure modes
- chưa ép người học nghĩ về rollback/migration
- chưa ép người học nghĩ về cost envelope
- chưa ép người học xác định abuse/security model

### Khái niệm hiện đại cần map thêm
- SLI: latency p50/p95/p99, error rate, durability
- SLO: ví dụ API đọc p95 < 200ms, write success > 99.95%
- Error budget: được phép fail bao nhiêu để cân bằng tốc độ release
- Blast radius: lỗi phần nào lan ra đến đâu
- Operational readiness review
- Cost per request / cost per tenant / cost per GB

### Câu hỏi production review thêm
- Nếu service lỗi 1 phần, người dùng thấy gì?
- Nếu deploy fail, rollback trong bao lâu?
- Mục tiêu availability thật là bao nhiêu?
- Nếu traffic tăng 10x, bottleneck nào vỡ đầu tiên?
- Ai là owner khi hệ thống bị paged lúc 3 giờ sáng?

---

## 3.2 Performance vs scalability / latency vs throughput / CAP / consistency

### Repo gốc dạy gì
- phân biệt performance và scalability
- latency khác throughput
- consistency vs availability
- CAP và consistency patterns cơ bản

### Điểm mạnh
- tạo mindset “mọi thứ là trade-off”
- người mới dễ xây nền đúng
- không quá thiên lệch một trường phái

### Còn thiếu gì
- chưa nối consistency với business semantics cụ thể
- chưa nói rõ session consistency, read-your-writes, monotonic reads
- chưa nói về tail latency và p99
- chưa nói về coordinated omission khi benchmark
- chưa nói về degradation policy khi quá tải

### Khái niệm hiện đại cần map thêm
- Read-your-writes consistency
- Monotonic reads
- Causal consistency
- Tail latency management
- Graceful degradation
- Brownout mode
- Load shedding
- Adaptive concurrency limits

### Câu hỏi production review thêm
- Tính nhất quán nào thực sự cần cho từng workflow?
- Người dùng có chấp nhận dữ liệu cũ trong bao lâu?
- Khi hệ thống quá tải, ta fail-closed hay degrade gracefully?
- p99 có đang tốt không hay chỉ p50 đẹp?

---

## 3.3 DNS / CDN / Load Balancer / Reverse Proxy

### Repo gốc dạy gì
- request đi qua các lớp edge
- push vs pull CDN
- L4 vs L7 LB
- reverse proxy khác LB

### Điểm mạnh
- giải thích rõ cho người mới
- đủ tốt để hiểu request path cơ bản
- giúp tránh nhầm lẫn giữa các thành phần edge phổ biến

### Còn thiếu gì
- chưa nói sâu về global traffic management
- chưa nói về anycast hoặc region-aware routing
- chưa nói nhiều về WAF, rate limiting, bot mitigation
- chưa nói về cache purge strategy và stale serving strategy
- chưa nói về origin protection, origin shield, failover đa vùng

### Khái niệm hiện đại cần map thêm
- Global load balancing / geo routing
- API gateway
- WAF
- Bot detection / abuse prevention
- Origin shielding
- Request coalescing at edge
- Stale-while-revalidate / stale-if-error
- DDoS mitigation
- TLS certificate automation
- Edge authorization patterns

### Câu hỏi production review thêm
- Khi origin chết, edge có phục vụ stale content được không?
- Rate limiting nằm ở edge hay app?
- Có chiến lược regional failover không?
- Nếu 1 region down, DNS/LB chuyển traffic ra sao?

---

## 3.4 Application layer / microservices / service discovery

### Repo gốc dạy gì
- tách web layer và app layer
- microservices là một pattern có lợi và có giá phải trả
- service discovery giúp services tìm nhau

### Điểm mạnh
- không cực đoan thần thánh hóa microservices
- giới thiệu đúng hướng về separation of responsibilities
- nhắc đến complexity của distributed services

### Còn thiếu gì
- chưa nhấn mạnh modular monolith là default tốt ở nhiều team
- chưa nói về domain boundaries và bounded contexts
- chưa nói về contract testing và schema compatibility
- chưa nói về retry storms, circuit breakers, timeout budgets
- chưa nói về workflow orchestration vs choreography
- chưa nói về platform maturity requirement để sống với microservices

### Khái niệm hiện đại cần map thêm
- Modular monolith as default architecture
- Domain-driven boundaries
- Consumer-driven contracts
- Timeout budget propagation
- Circuit breakers
- Service mesh trade-offs
- Request hedging
- Outbox / inbox patterns
- Saga patterns
- Platform engineering / internal developer platform

### Câu hỏi production review thêm
- Tại sao phải tách service này ra, không phải do hype chứ?
- Team vận hành có đủ năng lực chạy microservices không?
- Contract giữa services version như nào?
- Nếu service B chậm, service A degrade ra sao?

---

## 3.5 Database: replication, federation, sharding, denormalization, SQL tuning, SQL vs NoSQL

### Repo gốc dạy gì
- các pattern scale DB cổ điển
- SQL vẫn có chỗ đứng mạnh
- NoSQL có nhiều loại workload phù hợp
- indexing, denormalization, sharding là các đòn quan trọng

### Điểm mạnh
- rất tốt cho người mới học scale data layer
- framing SQL vs NoSQL khá cân bằng
- nhấn mạnh benchmark và profile trước khi tối ưu

### Còn thiếu gì
- thiếu schema evolution strategy
- thiếu online migration strategy
- thiếu partition-key design ở mức sâu
- thiếu hot partition / skew / rebalancing playbook
- thiếu outbox và data correctness across boundaries
- thiếu retention, archival, legal delete, backfill
- một số tuning tips mang màu classic, cần áp dụng thận trọng vào DB hiện đại

### Khái niệm hiện đại cần map thêm
- Online schema migration
- Backfill strategy
- Dual write avoidance
- Change Data Capture (CDC)
- Outbox pattern
- Idempotent writes
- Partition-key modeling
- Time-series partitioning
- Hot shard mitigation
- Data lifecycle management
- Archival and cold storage
- GDPR/PII deletion workflows
- Multi-tenant data isolation patterns

### Câu hỏi production review thêm
- Partition key chọn theo entity, time, hay tenant?
- Nếu cần đổi schema bảng lớn, migrate thế nào không downtime?
- Replica lag có ảnh hưởng UX nào?
- Data retention là bao lâu? archived ra đâu?
- Nếu write đi qua nhiều storage systems thì correctness đảm bảo sao?

---

## 3.6 Cache

### Repo gốc dạy gì
- cache-aside, write-through, write-behind, refresh-ahead
- cache giúp giảm latency và absorb hot traffic
- cache invalidation là bài toán khó

### Điểm mạnh
- là phần cực hữu ích cho người học hệ thống
- có đủ pattern căn bản để reasoning đúng
- tránh được kiểu nghĩ “cache = cứ thêm Redis là xong”

### Còn thiếu gì
- chưa đi sâu vào cache stampede
- chưa nói về thundering herd, request collapsing
- chưa nói negative caching
- chưa nói stale-if-error, stale-while-revalidate
- chưa nói cache warmup khi deploy hoặc failover
- chưa nói hot key/hot tenant isolation
- chưa nói eviction policy impact ở production

### Khái niệm hiện đại cần map thêm
- Cache stampede protection
- Request coalescing
- Negative caching
- Stale-while-revalidate
- Cache warmup
- Hot key detection
- Admission control
- Multi-tier cache design
- Tenant-aware cache isolation
- Consistent hashing for cache nodes
- Cache observability: hit ratio, miss penalty, eviction rate

### Câu hỏi production review thêm
- Khi cache node chết, latency tăng bao nhiêu?
- Hot key thì xử lý thế nào?
- Có serve stale khi backend lỗi không?
- Cache miss storm có làm sập DB không?
- TTL đang dựa trên business semantics hay đoán mò?

---

## 3.7 Asynchronism / message queue / task queue / back pressure

### Repo gốc dạy gì
- queue giúp tách việc nặng ra khỏi request path
- task queues phù hợp background jobs
- back pressure giúp bảo vệ hệ thống khi quá tải

### Điểm mạnh
- giải thích đúng tại sao async tồn tại
- nhắc tới back pressure, đây là tín hiệu tư duy tốt
- đủ nền để người học bắt đầu reasoning về worker systems

### Còn thiếu gì
- chưa nói sâu về delivery semantics
- chưa nói idempotent consumers
- chưa nói ordering guarantees và partitioned ordering
- chưa nói dead-letter queues
- chưa nói poison messages và replay
- chưa nói event schema evolution
- chưa nói workflow orchestration engines
- chưa phân biệt rõ command queue, event bus, stream log

### Khái niệm hiện đại cần map thêm
- At-least-once delivery
- At-most-once vs exactly-once myths
- Idempotency keys
- Dedup windows
- Dead-letter queues
- Replay strategies
- Poison message handling
- Consumer lag monitoring
- Event versioning
- Outbox / CDC publishing
- Workflow engines (Temporal, Cadence)
- Stream processing semantics

### Câu hỏi production review thêm
- Nếu message bị xử lý 2 lần thì chuyện gì xảy ra?
- DLQ policy là gì?
- Consumer lag tăng thì degrade thế nào?
- Có cần ordered processing không? ordered theo key nào?
- Event schema thay đổi backward compatible không?

---

## 3.8 Communication: HTTP / TCP / UDP / RPC / REST

### Repo gốc dạy gì
- giải thích cơ bản về HTTP, TCP, UDP, RPC, REST
- có so sánh REST và RPC khá dễ hiểu

### Điểm mạnh
- đủ nền cho interview và hệ thống cơ bản
- giúp người mới biết mỗi lựa chọn phù hợp ngữ cảnh khác nhau
- không đóng khung tất cả vào REST

### Còn thiếu gì
- chưa nói gRPC, HTTP/2, HTTP/3
- chưa nói streaming patterns
- chưa nói idempotency keys cho POST
- chưa nói deadline propagation giữa services
- chưa nói API versioning và deprecation policy
- chưa nói WebSocket, SSE, long polling trade-offs
- chưa nói pagination/cursor design

### Khái niệm hiện đại cần map thêm
- gRPC
- HTTP/2 multiplexing
- HTTP/3 and QUIC awareness
- Server streaming / bidi streaming
- Idempotency-Key header
- Deadline propagation
- Structured error models
- API versioning strategies
- Cursor-based pagination
- WebSocket vs SSE vs polling
- Contract-first API design

### Câu hỏi production review thêm
- API này cần request-response hay streaming?
- Client retry POST có tạo duplicate side effects không?
- Deadline có propagate xuống downstream không?
- Breaking changes cho client xử lý bằng cách nào?

---

## 3.9 Security

### Repo gốc dạy gì
- security là một concern cần được xét tới

### Điểm mạnh
- ít nhất có nhắc đây là một dimension bắt buộc

### Còn thiếu gì
- thiếu gần như toàn bộ security architecture production-level
- thiếu authn/authz model
- thiếu secrets management
- thiếu audit logging
- thiếu data classification và PII handling
- thiếu abuse prevention
- thiếu supply chain security

### Khái niệm hiện đại cần map thêm
- Authentication and authorization boundaries
- RBAC / ABAC
- Secrets rotation
- KMS/HSM integration
- Audit logging
- PII classification
- Token lifecycle
- Rate limiting for abuse prevention
- Threat modeling
- Dependency and supply chain security
- Tenant isolation
- Data residency and compliance requirements

### Câu hỏi production review thêm
- Ai được phép gọi API này?
- Secrets rotate thế nào?
- Có audit trail cho hành động nhạy cảm không?
- PII được mã hóa ở đâu?
- Abuse/spam/fraud model là gì?

---

## 3.10 System design interview questions with solutions

### Repo gốc dạy gì
- 8 bài system design mẫu có structure tốt
- dùng use cases, assumptions, estimates, architecture, snippets

### Điểm mạnh
- cực tốt để luyện muscle memory
- giúp biến kiến thức rời rạc thành bài trả lời hoàn chỉnh
- mỗi bài đại diện cho một nhóm pattern khác nhau

### Còn thiếu gì
- solutions thiên về representative interview answer
- chưa đủ operational detail để biến thành implementation plan production
- chưa cover observability, incident response, staged rollout, abuse/security/cost đầy đủ

### Khái niệm hiện đại cần map thêm
Áp chung cho mọi bài:
- SLO/SLI
- Failure modes
- Runbooks
- Idempotency and retries
- Capacity guardrails
- Cost guardrails
- Security and abuse prevention
- Observability and tracing
- Rollout/rollback strategy
- Data migration strategy

### Câu hỏi production review thêm
- Nếu một dependency chết, hệ thống degrade ra sao?
- Mình theo dõi success như thế nào sau deploy?
- Nếu traffic lệch region hoặc lệch tenant thì sao?
- Cơ chế repair/reconcile dữ liệu là gì?

---

## 3.11 Real world architectures / company blogs

### Repo gốc dạy gì
- mở cánh cửa sang các bài blog và case study thực tế
- tạo thói quen đọc hệ thống thật

### Điểm mạnh
- rất tốt như một curated jumping-off point
- giúp người học không chỉ ở trong sách giáo khoa

### Còn thiếu gì
- chưa phân loại theo domain learning path
- chưa phân loại theo level khó
- chưa gắn từng reading với competency cụ thể
- nhiều link có giá trị lịch sử hơn là best practice mới nhất

### Khái niệm hiện đại cần map thêm
- domain-based reading tracks:
  - search
  - commerce
  - fintech
  - marketplace
  - social feed
  - messaging
  - observability platforms
  - ML/AI systems
- paper-to-practice mapping
- architecture decision journals
- lessons learned from incidents

### Câu hỏi production review thêm
- Bài này dạy pattern gì thực sự?
- Pattern đó còn đúng trong bối cảnh cloud-native hiện nay không?
- Có bài hậu kiểm sự cố nào liên quan không?

---

## 4. Map theo các bài solution tiêu biểu

## 4.1 Pastebin

### Repo gốc cover tốt
- short ID generation
- metadata + object storage
- basic analytics

### Cần bổ sung production-ready
- abuse prevention
- malware scanning
- content moderation
- rate limiting
- lifecycle deletion correctness
- legal hold / takedown workflows
- storage tiering and retention

### Rewrite checklist
- SLO đọc paste là bao nhiêu?
- spam control thế nào?
- duplicate create retries có tạo 2 paste không?
- expired content purge có lag chấp nhận được không?

---

## 4.2 Twitter timeline and search

### Repo gốc cover tốt
- fanout strategies
- timeline caching
- search indexing
- notifications async

### Cần bổ sung production-ready
- celebrity problem mitigation cụ thể hơn
- ranking pipeline tách khỏi storage pipeline
- trust & safety / spam / abuse
- search freshness SLA
- index rebuild strategy
- feed correctness vs freshness trade-off

### Rewrite checklist
- fanout theo user class hay global strategy?
- p99 feed load là bao nhiêu?
- ranking dependency fail thì fallback thế nào?
- search lag bao nhiêu là chấp nhận được?

---

## 4.3 Web crawler

### Repo gốc cover tốt
- distributed crawling
- dedup
- fetch/parse/requeue basics

### Cần bổ sung production-ready
- robots compliance caching
- domain reputation and crawl budgets
- poison host isolation
- retry policies by failure class
- content fingerprinting quality
- storage lifecycle
- observability cho lag, failure, host saturation

### Rewrite checklist
- frontier có priority không?
- host-level throttling tính ra sao?
- nếu parser lỗi hàng loạt thì circuit break thế nào?

---

## 4.4 Scaling on AWS

### Repo gốc cover tốt
- staged scaling mindset
- bottleneck-driven evolution
- không overengineer từ đầu

### Cần bổ sung production-ready
- IaC
- autoscaling signals dựa trên latency/queue depth/business metrics
- disaster recovery
- region strategy
- observability stack
- budget alarms
- security baselines
- deployment strategy (blue/green, canary)

### Rewrite checklist
- scale signal là CPU hay business latency?
- cost tăng theo stage được kiểm soát không?
- DR target là gì? RTO/RPO là bao nhiêu?

---

## 5. Các lớp kiến thức nên thêm vào sau khi học repo gốc

## 5.1 Reliability and operations
- SLI/SLO
- error budgets
- incident management
- runbooks
- oncall readiness
- graceful degradation
- chaos testing mức hợp lý

## 5.2 Data correctness
- idempotency
- deduplication
- reconciliation jobs
- consistency theo workflow
- schema evolution
- online migrations
- backfills

## 5.3 Observability
- logs có cấu trúc
- metrics theo RED/USE
- distributed tracing
- dashboard cho golden signals
- alert tuning chống noisy alerts
- business metrics alongside system metrics

## 5.4 Delivery and change management
- feature flags
- canary releases
- blue/green deploys
- rollback safety
- contract compatibility checks
- migration plans

## 5.5 Security and abuse
- authn/authz
- secrets management
- PII handling
- audit logs
- fraud/spam/abuse prevention
- dependency/supply chain review

## 5.6 Cost-aware architecture
- cost per request
- cost per tenant
- storage growth guardrails
- cache efficiency economics
- compute precomputation trade-offs
- alerting on spend anomalies

---

## 6. Production-ready design review template

Dùng template này khi rewrite bất kỳ bài nào từ repo gốc.

```md
# Production-Ready Design Review

## 1. Functional requirements
## 2. Non-functional requirements
## 3. SLO/SLI targets
## 4. Capacity assumptions and growth model
## 5. Data model and lifecycle
## 6. API/contracts
## 7. High-level architecture
## 8. Scalability strategy
## 9. Reliability and failure modes
## 10. Observability
## 11. Security and abuse prevention
## 12. Cost model and efficiency levers
## 13. Deployment, migration, rollback
## 14. Open risks and trade-offs
```

---

## 7. Checklist chuyển từ interview answer sang production answer

Một câu trả lời chỉ mới ở mức interview nếu:
- chỉ có architecture diagram
- chỉ có cache/DB/LB/queue
- không có SLO
- không có failure modes
- không có observability
- không có rollback
- không có cost
- không có security/abuse model

Một câu trả lời bắt đầu production-ready khi có thêm:
- [ ] SLO/SLI rõ
- [ ] degradation strategy
- [ ] idempotency semantics
- [ ] retry/backoff/DLQ policy
- [ ] observability plan
- [ ] rollout/rollback plan
- [ ] schema/migration plan
- [ ] security boundaries
- [ ] cost guardrails
- [ ] operational ownership

---

## 8. Kết luận

`system-design-primer` rất đáng học, nhưng nên được dùng đúng vai trò:
- nó là lớp foundation rất mạnh
- nó không phải production architecture playbook hoàn chỉnh

Cách dùng đúng:
1. Học toàn bộ repo để xây tư duy nền.
2. Với mỗi section, bổ sung lớp hiện đại: observability, correctness, rollout, security, cost.
3. Rewrite ít nhất 1-3 bài solution bằng production-ready template.
4. Chỉ khi đó kiến thức từ repo mới bắt đầu chuyển thành năng lực thiết kế hệ thống thật.
