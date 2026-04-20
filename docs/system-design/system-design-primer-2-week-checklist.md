# System Design Primer - Roadmap 2 Tuần Dạng Checklist

Mục tiêu của tài liệu này là biến việc đọc `donnemartin/system-design-primer` từ kiểu đọc lan man thành một chương trình học 14 ngày có đầu ra rõ ràng.

Tài liệu này ưu tiên:
- có checklist hằng ngày
- có thời lượng gợi ý
- có output mẫu từng ngày
- có câu hỏi tự kiểm tra
- có hướng nâng từ interview thinking sang production thinking

---

## 0. Nguyên tắc học

### 0.1 Không đọc thụ động
Mỗi topic phải trả lời được 3 câu:
1. Nó giải quyết vấn đề gì?
2. Trade-off lớn nhất của nó là gì?
3. Khi nào không nên dùng?

### 0.2 Luôn tự trả lời trước khi xem solution
Với mỗi bài design:
- tự làm 20-30 phút trước
- chỉ sau đó mới xem solution trong repo
- cuối cùng viết lại theo lời của mình

### 0.3 Mỗi ngày phải có output hữu hình
Không kết thúc ngày học nếu chưa có ít nhất một trong các thứ sau:
- 1 note markdown
- 1 bảng trade-off
- 1 sơ đồ
- 1 câu trả lời system design dạng đầy đủ

### 0.4 Luôn thêm cột production gap
Sau mỗi ngày, note nên có 3 cột:
- Concepts
- Trade-offs
- Production gaps

Ví dụ:

| Concepts | Trade-offs | Production gaps |
|---|---|---|
| Cache-aside, write-through | Fast read vs stale data | Stampede, negative caching, cache warmup |

---

## 1. Chuẩn bị trước ngày 1

### Checklist setup
- [ ] Clone hoặc mở repo `https://github.com/donnemartin/system-design-primer`
- [ ] Tạo folder notes riêng, ví dụ `notes/system-design-primer/`
- [ ] Tạo 14 file markdown, mỗi file ứng với 1 ngày
- [ ] Tạo một file tổng hợp tên `system-design-master-cheatsheet.md`
- [ ] Tạo một file tên `production-gaps.md`

### Cấu trúc note khuyến nghị

```text
notes/system-design-primer/
  day-01.md
  day-02.md
  ...
  day-14.md
  system-design-master-cheatsheet.md
  production-gaps.md
```

### Template note hằng ngày

```md
# Day XX

## Nội dung đọc
- 

## Concepts
- 

## Trade-offs
- 

## Production gaps
- 

## Bài tập tự làm
- 

## Output cuối ngày
- 

## Câu hỏi tự kiểm tra
- 
```

---

## 2. Roadmap 14 ngày

## Ngày 1 - Học cách trả lời system design

### Thời lượng gợi ý
- 60-90 phút

### Đọc
- README:
  - Motivation
  - Study guide
  - How to approach a system design interview question

### Mục tiêu
- hiểu repo này dùng để làm gì
- hiểu flow 4 bước trả lời system design
- biết tại sao requirements và constraints luôn đi trước kiến trúc

### Checklist
- [ ] Đọc phần Motivation
- [ ] Đọc phần Study guide
- [ ] Đọc phần How to approach a system design interview question
- [ ] Viết lại flow trả lời 4 bước bằng lời của mình
- [ ] Tạo template trả lời chuẩn cho mọi câu system design
- [ ] Ghi ra ít nhất 5 câu clarification questions hay dùng

### Output bắt buộc
- 1 file `day-01.md`
- 1 template trả lời system design tổng quát

### Output mẫu

```md
## Template trả lời system design
1. Functional requirements
2. Non-functional requirements
3. Constraints and assumptions
4. Capacity estimation
5. API design
6. Data model
7. High-level architecture
8. Core component deep dive
9. Scaling plan
10. Reliability and failure handling
11. Security and abuse prevention
12. Trade-offs and alternatives
```

### Câu hỏi tự kiểm tra
- Tại sao không nên nhảy ngay vào database và cache?
- Functional requirements khác non-functional requirements ở đâu?
- Nếu interviewer hỏi mơ hồ, mình nên hỏi lại những gì?

### Tiêu chí hoàn thành ngày 1
- [ ] Mình có thể tự nói flow trả lời trong 2-3 phút mà không nhìn note
- [ ] Mình có một template dùng lại được cho các ngày sau

---

## Ngày 2 - Trade-off nền tảng

### Thời lượng gợi ý
- 90 phút

### Đọc
- Performance vs scalability
- Latency vs throughput
- Availability vs consistency
- CAP theorem
- Consistency patterns
- Availability patterns

### Mục tiêu
- phân biệt performance và scalability
- hiểu CAP theo kiểu thực dụng
- biết eventual consistency có ý nghĩa gì với business

### Checklist
- [ ] Đọc Performance vs scalability
- [ ] Đọc Latency vs throughput
- [ ] Đọc Availability vs consistency
- [ ] Đọc CAP theorem
- [ ] Đọc Consistency patterns
- [ ] Đọc Availability patterns
- [ ] Viết bảng so sánh 3 cặp trade-off lớn
- [ ] Viết 3 ví dụ business chọn CP và 3 ví dụ chọn AP

### Output bắt buộc
- 1 bảng trade-off
- 1 note giải thích CAP bằng tiếng Việt đơn giản

### Output mẫu

```md
## Performance vs Scalability
- Performance problem: 1 user cũng chậm
- Scalability problem: 1 user nhanh nhưng đông người thì chậm

## CP phù hợp khi
- thanh toán
- tồn kho chính xác
- giao dịch tài chính

## AP phù hợp khi
- feed social
- analytics dashboard
- đếm view gần realtime
```

### Câu hỏi tự kiểm tra
- Eventual consistency có chấp nhận được cho giỏ hàng không?
- Tại sao partition tolerance gần như là thứ bắt buộc phải chịu?
- Availability cao có phải luôn tốt hơn consistency cao không?

### Tiêu chí hoàn thành ngày 2
- [ ] Mình tự giải thích được CAP mà không rơi vào kiểu thuộc lòng sách giáo khoa
- [ ] Mình biết mỗi hệ thống cần consistency level khác nhau theo workflow

---

## Ngày 3 - DNS, CDN, Load Balancer, Reverse Proxy

### Thời lượng gợi ý
- 90-120 phút

### Đọc
- Domain name system
- Content delivery network
- Load balancer
- Reverse proxy

### Mục tiêu
- hiểu đường đi request từ client tới backend
- phân biệt CDN, LB, reverse proxy
- hiểu L4 vs L7 ở mức đủ dùng

### Checklist
- [ ] Đọc DNS
- [ ] Đọc CDN
- [ ] Đọc Load balancer
- [ ] Đọc Reverse proxy
- [ ] Vẽ sơ đồ request path
- [ ] Viết bảng phân biệt CDN vs LB vs reverse proxy
- [ ] Ghi ra 3 bottleneck có thể nằm ở edge layer

### Output bắt buộc
- 1 sơ đồ request path
- 1 bảng phân biệt vai trò các lớp edge

### Output mẫu

```md
User -> DNS -> CDN -> Load Balancer -> Reverse Proxy/API Gateway -> App -> Cache/DB

CDN:
- giảm latency địa lý
- offload static content

Load Balancer:
- chia traffic
- health check
- giảm single point of failure

Reverse Proxy:
- SSL termination
- caching
- compression
- static file serving
- routing
```

### Câu hỏi tự kiểm tra
- Pull CDN khác push CDN thế nào?
- Reverse proxy có cần kể cả khi chỉ có 1 app server không?
- LB có thể thành bottleneck kiểu gì?

### Tiêu chí hoàn thành ngày 3
- [ ] Mình mô tả được request path trong 1 phút
- [ ] Mình không còn dùng lẫn lộn CDN, LB, reverse proxy

---

## Ngày 4 - Application layer và Communication

### Thời lượng gợi ý
- 90 phút

### Đọc
- Application layer
- Microservices
- Service discovery
- HTTP
- TCP
- UDP
- RPC
- REST

### Mục tiêu
- hiểu app layer dùng để tách cái gì
- hiểu lúc nào REST hợp, lúc nào RPC hợp
- hiểu TCP/UDP theo use case chứ không chỉ định nghĩa

### Checklist
- [ ] Đọc Application layer
- [ ] Đọc Microservices
- [ ] Đọc Service discovery
- [ ] Đọc HTTP/TCP/UDP/RPC/REST
- [ ] Tự viết bảng so sánh REST vs RPC
- [ ] Tự viết bảng so sánh TCP vs UDP
- [ ] Chọn 1 sản phẩm quen thuộc và nêu public API + internal communication phù hợp

### Output bắt buộc
- 2 bảng so sánh
- 1 note “nếu thiết kế app này thì public API dùng gì, internal API dùng gì”

### Output mẫu

```md
REST phù hợp:
- public API
- resource-centric
- stateless
- dễ cache, dễ integrate

RPC phù hợp:
- internal services
- low-latency calls
- strongly typed contracts
- behavior-centric

TCP phù hợp:
- database, HTTP, SSH

UDP phù hợp:
- realtime gaming
- voice/video realtime
```

### Câu hỏi tự kiểm tra
- Tại sao microservices không phải bước scale đầu tiên?
- Vì sao public API thường dùng REST/HTTP hơn internal RPC?
- TCP chậm hơn UDP ở đâu?

### Tiêu chí hoàn thành ngày 4
- [ ] Mình có thể defend lựa chọn REST vs RPC theo ngữ cảnh
- [ ] Mình hiểu splitting app layer không đồng nghĩa phải làm microservices

---

## Ngày 5 - Database fundamentals

### Thời lượng gợi ý
- 120 phút

### Đọc
- Database
- RDBMS
- replication
- federation
- sharding
- denormalization
- SQL tuning
- NoSQL
- SQL or NoSQL

### Mục tiêu
- hiểu các pattern scale DB cổ điển
- biết vì sao SQL vẫn sống khỏe
- biết NoSQL không phải “magic scale button”

### Checklist
- [ ] Đọc toàn bộ phần Database
- [ ] Viết bảng replication, federation, sharding, denormalization
- [ ] Viết decision table SQL vs NoSQL
- [ ] Tự chọn 3 use case và chọn DB cho từng case
- [ ] Ghi ra 5 production gaps còn thiếu của section này

### Output bắt buộc
- 1 decision matrix chọn database
- 1 note về shard key và hotspot

### Output mẫu

```md
SQL phù hợp khi:
- cần transaction mạnh
- dữ liệu quan hệ rõ
- query phức tạp
- schema ổn định

NoSQL phù hợp khi:
- ingest lớn
- schema linh hoạt
- workload key-based đơn giản
- throughput rất cao

Cảnh báo production:
- chọn shard key sai sẽ tạo hotspot
- replication lag ảnh hưởng read-after-write
- denormalization tăng write complexity
```

### Câu hỏi tự kiểm tra
- Replication giải quyết được gì và không giải quyết được gì?
- Federation khác sharding ở đâu?
- Khi nào denormalization hợp lý?

### Tiêu chí hoàn thành ngày 5
- [ ] Mình giải thích được 4 pattern scale DB mà không nhầm lẫn
- [ ] Mình không còn mindset “nhiều user = phải NoSQL”

---

## Ngày 6 - Cache và Async

### Thời lượng gợi ý
- 120 phút

### Đọc
- Cache
- cache-aside
- write-through
- write-behind
- refresh-ahead
- Asynchronism
- message queues
- task queues
- back pressure

### Mục tiêu
- hiểu cache strategy khác nhau giải quyết bài toán gì
- hiểu queue không phải thuốc thần
- hiểu back pressure là dấu hiệu của tư duy production tốt

### Checklist
- [ ] Đọc toàn bộ phần Cache
- [ ] Đọc toàn bộ phần Asynchronism
- [ ] Viết bảng so sánh 4 cache strategy
- [ ] Thiết kế cache strategy cho API “get feed” hoặc “get product detail”
- [ ] Thiết kế async workflow cho 1 job nặng
- [ ] Ghi ra retry, dedup, DLQ là production gaps còn thiếu

### Output bắt buộc
- 1 bảng cache strategies
- 1 sơ đồ async workflow

### Output mẫu

```md
Cache-aside:
- đơn giản
- phổ biến
- dễ stale
- cache miss tốn 3 bước

Write-through:
- đọc nhanh sau write
- dữ liệu cache ít stale hơn
- write chậm hơn

Write-behind:
- write nhanh
- có rủi ro mất dữ liệu

Refresh-ahead:
- tốt cho hot keys đoán trước được
- có thể lãng phí nếu đoán sai
```

### Câu hỏi tự kiểm tra
- Cache invalidation khó ở đâu?
- Queue đầy lên thì làm sao?
- Tại sao duplicate delivery là chuyện bình thường ở nhiều hệ thống queue?

### Tiêu chí hoàn thành ngày 6
- [ ] Mình biết chọn cache strategy theo workload chứ không chỉ “xài Redis”
- [ ] Mình biết khi nào async có ích và khi nào chỉ tăng complexity

---

## Ngày 7 - Tổng hợp tuần 1

### Thời lượng gợi ý
- 60-90 phút

### Mục tiêu
- kết nối các khái niệm rời rạc thành một hệ thống hoàn chỉnh
- chuẩn bị bước vào tuần luyện bài design

### Checklist
- [ ] Đọc lại note ngày 1-6
- [ ] Làm 1 mindmap tổng
- [ ] Tự trả lời 10 câu nhanh không nhìn tài liệu
- [ ] Tạo file `system-design-master-cheatsheet.md`
- [ ] Viết 10 production gaps lớn nhất repo chưa cover sâu

### 10 câu hỏi tự kiểm tra gợi ý
- [ ] CDN khác app cache thế nào?
- [ ] L4 vs L7 LB khác nhau ở đâu?
- [ ] Read replica gây vấn đề gì?
- [ ] Cache-aside khác write-through thế nào?
- [ ] Khi nào queue là lựa chọn sai?
- [ ] REST yếu hơn RPC ở đâu?
- [ ] Eventual consistency có ảnh hưởng UX thế nào?
- [ ] Denormalization đổi lấy cái gì?
- [ ] Sharding cứu được bottleneck nào?
- [ ] Reverse proxy khác LB ra sao?

### Output bắt buộc
- 1 cheat sheet tổng hợp
- 1 mindmap hoặc bảng tổng kết lớn

---

## Ngày 8 - Bài Pastebin

### Thời lượng gợi ý
- 90 phút

### Đọc
- README mục Pastebin
- `solutions/system_design/pastebin/README.md`

### Mục tiêu
- hiểu short link generation
- hiểu metadata + object storage
- hiểu lookup + expiry + analytics cơ bản

### Checklist
- [ ] Tự làm 20-30 phút trước khi xem solution
- [ ] Viết use cases
- [ ] Viết assumptions và rough estimates
- [ ] Thiết kế API tạo paste và đọc paste
- [ ] Thiết kế schema metadata
- [ ] Chọn cách sinh short ID
- [ ] Sau đó mới đọc solution repo
- [ ] So sánh solution của mình với repo
- [ ] Thêm production gaps: abuse, spam, rate limit, malware scan

### Output bắt buộc
- 1 design Pastebin của riêng bạn

### Output mẫu

```md
API:
POST /pastes
GET /p/{short_id}

Metadata table:
- short_id
- object_path
- created_at
- expires_at
- owner_id nullable
- status

Production gaps cần thêm:
- abuse prevention
- content moderation
- rate limiting
- malicious content scanning
- lifecycle deletion jobs
```

### Câu hỏi tự kiểm tra
- Tại sao nên tách metadata DB và nội dung object store?
- ID generation collision xử lý thế nào?
- Analytics có cần realtime không?

---

## Ngày 9 - Bài Web Crawler

### Thời lượng gợi ý
- 90-120 phút

### Đọc
- `solutions/system_design/web_crawler/README.md`

### Mục tiêu
- hiểu queue frontier
- hiểu dedup URL
- hiểu politeness/rate limiting cho crawling
- hiểu phân tán workers

### Checklist
- [ ] Tự design crawler trước
- [ ] Xác định frontier queue
- [ ] Xác định URL dedup storage
- [ ] Xác định robots/politeness logic
- [ ] Xác định parser, fetcher, scheduler, storage
- [ ] Đọc solution repo
- [ ] So sánh điểm khác biệt
- [ ] Bổ sung production gaps: retries, bad hosts, poison domains, crawl budgets

### Output bắt buộc
- 1 sơ đồ crawler pipeline
- 1 bảng component -> responsibility

### Output mẫu

```md
Crawler pipeline:
Scheduler -> Frontier Queue -> Fetcher -> Parser -> URL Extractor -> Dedup -> Requeue -> Storage/Index

Production gaps:
- host-level throttling
- robots.txt cache
- distributed dedup correctness
- retry policy theo status code
- backoff theo domain reputation
```

### Câu hỏi tự kiểm tra
- Làm sao tránh crawl trùng?
- Làm sao tránh DDOS website người khác?
- Frontier queue có cần priority không?

---

## Ngày 10 - Bài Twitter timeline và search

### Thời lượng gợi ý
- 120 phút

### Đọc
- `solutions/system_design/twitter/README.md`

### Mục tiêu
- hiểu fanout on write vs fanout on read
- hiểu timeline caching
- hiểu search indexing
- hiểu async notifications

### Checklist
- [ ] Tự giải bài trước 30 phút
- [ ] Xác định write path cho tweet mới
- [ ] Xác định read path cho home timeline
- [ ] So sánh fanout on write và fanout on read
- [ ] Xác định nơi đặt search indexing
- [ ] Đọc solution repo
- [ ] Viết lại architecture theo hybrid approach nếu cần
- [ ] Thêm production gaps: celebrity problem, ranking, relevance, spam, trust & safety

### Output bắt buộc
- 1 bảng fanout strategy
- 1 sơ đồ write path và read path

### Output mẫu

```md
Fanout on write:
- đọc nhanh
- write đắt
- vỡ với celebrity users

Fanout on read:
- write rẻ
- read đắt
- ranking linh hoạt hơn

Hybrid:
- user thường fanout on write
- celebrity fanout on read
```

### Câu hỏi tự kiểm tra
- Celebrity user làm fanout on write hỏng kiểu gì?
- Search index nằm async hay sync?
- Feed ranking và feed storage có nên tách không?

---

## Ngày 11 - Social graph và query cache

### Thời lượng gợi ý
- 90 phút

### Đọc
- `solutions/system_design/social_graph/README.md`
- `solutions/system_design/query_cache/README.md`

### Mục tiêu
- hiểu workload graph khác CRUD thường như nào
- hiểu hot queries và cache layer
- hiểu mối quan hệ giữa storage pattern và access pattern

### Checklist
- [ ] Đọc social graph solution
- [ ] Đọc query cache solution
- [ ] Viết note: graph workloads đòi hỏi gì khác?
- [ ] Viết note: query cache cứu bottleneck nào và không cứu bottleneck nào?
- [ ] Ghi production gaps: graph consistency, fanout invalidation, hot partitions

### Output bắt buộc
- 1 note “Graph workloads vs CRUD workloads”
- 1 note “Hot data strategy”

### Output mẫu

```md
Graph workloads thường cần:
- adjacency queries nhanh
- fanout read patterns
- relationship traversal
- locality tốt

Cache không cứu được:
- shard key tệ
- write amplification
- query shape quá tệ
- missing index ở source of truth
```

### Câu hỏi tự kiểm tra
- Quan hệ many-to-many lớn làm SQL đau ở đâu?
- Cache query level dễ invalidation vì sao?
- Hot key khác hot partition thế nào?

---

## Ngày 12 - Mint và Sales Rank

### Thời lượng gợi ý
- 90-120 phút

### Đọc
- `solutions/system_design/mint/README.md`
- `solutions/system_design/sales_rank/README.md`

### Mục tiêu
- hiểu aggregation/reporting/ranking systems
- hiểu batch vs near realtime compute
- hiểu precompute thường cần khi nào

### Checklist
- [ ] Đọc Mint solution
- [ ] Đọc Sales Rank solution
- [ ] Viết bảng online compute vs precompute
- [ ] Chỉ ra chỗ nào dùng MapReduce/batch aggregation hợp lý
- [ ] Chỉ ra production gaps: freshness SLA, late data, recomputation, reconciliation

### Output bắt buộc
- 1 bảng online vs precompute
- 1 note về ranking pipeline

### Output mẫu

```md
Online compute:
- flexible
- realtime hơn
- tốn compute khi read

Precompute:
- read nhanh
- thích hợp ranking/reporting
- có độ trễ dữ liệu
- cần pipeline refresh/rebuild
```

### Câu hỏi tự kiểm tra
- Ranking nên update theo event, batch, hay hybrid?
- Nếu aggregation sai thì repair thế nào?
- Freshness SLA ảnh hưởng kiến trúc ra sao?

---

## Ngày 13 - Scale to millions on AWS

### Thời lượng gợi ý
- 120 phút

### Đọc
- `solutions/system_design/scaling_aws/README.md`

### Mục tiêu
- học tư duy evolution theo từng stage
- không overengineer từ ngày đầu
- hiểu bottleneck-driven scaling

### Checklist
- [ ] Đọc toàn bộ scaling_aws
- [ ] Viết lại 5-6 giai đoạn scale chính
- [ ] Nêu bottleneck ở từng giai đoạn
- [ ] Nêu vì sao thay đổi đó là đủ ở stage đó
- [ ] Viết staged scaling plan cho 1 app thật của bạn
- [ ] Thêm production gaps: IaC, autoscaling signals, observability, disaster recovery, cost controls

### Output bắt buộc
- 1 staged scaling plan
- 1 bảng stage -> bottleneck -> response

### Output mẫu

```md
Stage 1:
- single box
- bottleneck: CPU/DB/disk on one machine
- response: vertical scale

Stage 2:
- tách DB và static assets
- bottleneck: app tier saturation
- response: multiple app servers + LB

Stage 3:
- cache, CDN, replicas
- bottleneck: read load and latency
- response: absorb hot traffic
```

### Câu hỏi tự kiểm tra
- Khi nào vertical scaling đủ tốt?
- Khi nào tách DB ra box riêng là hợp lý?
- Scale theo bottleneck khác gì scale theo trend hype?

---

## Ngày 14 - Rewrite theo tư duy production-ready

### Thời lượng gợi ý
- 120 phút

### Mục tiêu
- chuyển kiến thức interview thành design thực chiến hơn
- thấy rõ repo thiếu gì và mình cần thêm gì

### Checklist
- [ ] Chọn 1-3 bài trong repo
- [ ] Rewrite lại theo template production
- [ ] Bổ sung observability
- [ ] Bổ sung idempotency/retry semantics
- [ ] Bổ sung abuse/security
- [ ] Bổ sung cost envelope
- [ ] Bổ sung rollout/rollback
- [ ] Bổ sung SLO/SLI
- [ ] Bổ sung failure modes

### Template rewrite production-ready

```md
# Production rewrite

## Functional requirements
## Non-functional requirements
## SLO/SLI
## Capacity assumptions
## Data model
## API and contracts
## High-level architecture
## Reliability and failure modes
## Observability
## Security and abuse prevention
## Cost controls
## Rollout and migration strategy
## Trade-offs
```

### Output bắt buộc
- 1 tài liệu rewrite hoàn chỉnh
- 1 file tổng hợp production gaps toàn repo

### Output mẫu

```md
Bản repo dạy:
- cache
- sharding
- queue
- basic scaling

Bản production cần thêm:
- idempotency keys
- tracing
- alerting
- schema evolution
- DLQ and replay
- cost guardrails
- runbooks
- rollback strategy
```

### Câu hỏi tự kiểm tra
- Kiến trúc của mình có operationally believable không?
- Nếu queue kẹt hoặc replica lag thì chuyện gì xảy ra?
- Nếu deploy lỗi thì rollback kiểu gì?

---

## 3. Checklist tổng cuối khóa

Sau 14 ngày, bạn nên tự check:

### Nền tảng
- [ ] Phân biệt rõ performance vs scalability
- [ ] Phân biệt rõ latency vs throughput
- [ ] Hiểu CAP theo kiểu thực dụng
- [ ] Hiểu consistency levels không chỉ là strong/eventual một cách máy móc

### Hạ tầng và traffic
- [ ] Mô tả được request path từ DNS tới app
- [ ] Phân biệt CDN, LB, reverse proxy
- [ ] Giải thích được L4 vs L7

### Ứng dụng và giao tiếp
- [ ] So sánh được REST vs RPC
- [ ] So sánh được TCP vs UDP
- [ ] Biết khi nào app layer nên tách riêng

### Dữ liệu
- [ ] Chọn SQL vs NoSQL có lý do
- [ ] Giải thích replication, federation, sharding, denormalization
- [ ] Biết shard key sai nguy hiểm ra sao

### Cache và async
- [ ] Chọn được cache strategy theo use case
- [ ] Biết queue cần retry, backoff, dedup, DLQ
- [ ] Hiểu back pressure là gì

### Bài design
- [ ] Tự giải được ít nhất 3 bài mà không nhìn solution
- [ ] Rewrite được ít nhất 1 bài theo production-ready template

---

## 4. Cách tự chấm mức độ thành thạo

### Mức 1 - Biết từ khóa
- đọc hiểu tài liệu
- nhắc lại được các khái niệm

### Mức 2 - Biết trade-off
- giải thích được tại sao chọn A thay vì B
- biết A hỏng trong ngữ cảnh nào

### Mức 3 - Biết thiết kế hoàn chỉnh
- tự làm được 1 bài system design tương đối có cấu trúc
- biết đưa assumptions và ước lượng tải

### Mức 4 - Biết production thinking
- biết đặt SLO
- biết nghĩ về failure modes
- biết nghĩ về migration, observability, idempotency, cost

Mục tiêu tối thiểu sau 2 tuần:
- từ Mức 1/2 lên chắc Mức 3
- bắt đầu chạm Mức 4

---

## 5. Bước tiếp theo sau roadmap này

Sau khi học xong 14 ngày, nên làm tiếp theo thứ tự:
1. Chọn 3 bài trong repo và rewrite theo production-ready style.
2. Đọc thêm real-world engineering posts theo domain bạn quan tâm.
3. Tự thiết kế 1 hệ thống của chính bạn: e-commerce, chat, analytics, search, booking.
4. Tập mock interview 45-60 phút có timer.
5. Bổ sung các chủ đề repo còn yếu: observability, idempotency, schema evolution, cost-aware design, abuse prevention.

---

## 6. Gợi ý file note đầu ra nên có sau 2 tuần

```text
notes/system-design-primer/
  day-01.md
  day-02.md
  day-03.md
  day-04.md
  day-05.md
  day-06.md
  day-07.md
  day-08-pastebin.md
  day-09-web-crawler.md
  day-10-twitter.md
  day-11-social-graph-query-cache.md
  day-12-mint-sales-rank.md
  day-13-scaling-aws.md
  day-14-production-rewrite.md
  system-design-master-cheatsheet.md
  production-gaps.md
```

Nếu hoàn thành được các file trên một cách nghiêm túc, bạn đã không còn ở mức “đọc repo cho biết”, mà đã bắt đầu biến repo thành năng lực thiết kế thực tế của mình.
