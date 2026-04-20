# AI-ready Project Standard

Mục tiêu của bộ tiêu chuẩn này là biến một codebase bình thường thành một codebase mà AI agent có thể đọc, hiểu, sửa, phát triển, và review một cách có kỷ luật.

Bộ chuẩn này tập trung giải 4 bài toán:
1. AI code nhanh nhưng hay đoán bừa.
2. AI làm đúng feature nhưng sai kiến trúc.
3. AI fix bug nhưng lan scope sang phần unrelated.
4. AI không tự nghĩ đủ sâu về scale, database, observability, và vận hành.

Tài liệu này được thiết kế để có thể bê gần như nguyên xi sang repo khác.

---

## 1. Nguyên tắc nền

### 1.1 AI là contributor có guardrails, không phải autopilot
AI được phép tăng tốc triển khai, nhưng không được tự quyết thay kiến trúc, boundary, hay chiến lược scale nếu chưa có tài liệu dẫn đường.

### 1.2 Repo phải dễ đọc cho người trước, AI hưởng lợi sau
Nếu con người không nhìn repo và hiểu nhanh được:
- app entrypoint ở đâu
- domain/module nằm đâu
- shared code nằm đâu
- nơi nào được sửa, nơi nào không
thì AI cũng sẽ làm việc kém.

### 1.3 Cấu trúc + luật + checklist quan trọng hơn prompt dài
Prompt chỉ là một lớp mỏng. Cái giúp AI làm ổn định là:
- structure rõ
- file chỉ dẫn chuẩn
- workflow chuẩn
- definition of done rõ
- review gate rõ

### 1.4 Ưu tiên modular monolith trước microservices
Trong phần lớn dự án, modular monolith là điểm cân bằng tốt nhất cho:
- tốc độ delivery
- đơn giản vận hành
- dễ hiểu với AI
- dễ scale đội ngũ
- dễ tách service sau này nếu cần

---

## 2. Thành phần bắt buộc của một AI-ready repo

Mỗi repo nên có tối thiểu:

```text
AGENTS.md
CLAUDE.md
README.md
docs/
  architecture/
  workflows/
  decisions/
.github/workflows/
```

Ý nghĩa:
- `AGENTS.md`: contract làm việc cho coding agent.
- `CLAUDE.md`: behavioral guardrails chống đoán bừa, overengineering, và sửa lan.
- `docs/architecture/`: nguồn sự thật về boundary, data flow, scale assumptions.
- `docs/workflows/`: quy trình feature, bugfix, performance review.
- `docs/decisions/`: ADRs để agent không tự ý đổi hướng kiến trúc.
- `.github/workflows/`: CI để biến rule thành thứ được kiểm tra tự động.

---

## 3. Cấu trúc thư mục chuẩn

### 3.1 Monorepo/fullstack chuẩn khuyến nghị

```text
repo/
  AGENTS.md
  CLAUDE.md
  README.md
  docs/
    architecture/
      system-overview.md
      domain-model.md
      api-boundaries.md
      scaling-assumptions.md
      db-decisions.md
    workflows/
      feature-delivery.md
      bugfix-flow.md
      performance-review.md
    decisions/
      adr-001-example.md
  apps/
    api/
      src/
        app/
          bootstrap/
          routes/
          middleware/
          providers/
        modules/
          auth/
          users/
          billing/
          notifications/
        shared/
          config/
          db/
          cache/
          queue/
          observability/
          utils/
        contracts/
        types/
      migrations/
      tests/
    web/
      src/
        app/
        features/
        shared/
      tests/
  packages/
    shared-types/
    sdk/
    ui/
    config/
  infra/
    docker/
    k8s/
    terraform/
    monitoring/
  scripts/
  .github/
    workflows/
  .hermes/
    plans/
```

### 3.2 Nếu chỉ có backend

```text
repo/
  AGENTS.md
  CLAUDE.md
  README.md
  docs/
    architecture/
    workflows/
    decisions/
  src/
    app/
    modules/
    shared/
    contracts/
    types/
  migrations/
  tests/
  scripts/
  infra/
  .github/workflows/
```

### 3.3 Nếu chỉ có frontend

```text
repo/
  AGENTS.md
  CLAUDE.md
  README.md
  docs/
    architecture/
    workflows/
  src/
    app/
    features/
    shared/
    lib/
    testing/
  tests/
  .github/workflows/
```

---

## 4. Nguyên tắc phân tầng code

### 4.1 `app/`
Composition root.
Chứa:
- bootstrap
- DI/provider wiring
- HTTP routing
- middleware
- app-level configuration

Không chứa business logic phức tạp.

### 4.2 `modules/`
Mỗi domain/feature là một module riêng.
Ví dụ:
- auth
- users
- billing
- notifications
- search
- orders

Mỗi module là đơn vị chính để AI đọc và sửa.

### 4.3 `shared/`
Chứa thứ dùng chung thực sự:
- config
- db client
- redis client
- queue client
- logger
- metrics
- tracing
- helpers dùng nhiều nơi

Không nhét business logic vào `shared/`.

### 4.4 `contracts/`
Schema giao tiếp giữa layer hoặc giữa services.
Có thể gồm:
- API request/response schema
- event schema
- DTOs public
- OpenAPI/generated types

### 4.5 `types/`
Shared types, không phải nơi nhét domain logic.

---

## 5. Cấu trúc bên trong một module

Ví dụ module `users`:

```text
src/modules/users/
  api/
    controller.ts
    dto.ts
    request-schema.ts
  service/
    create-user.ts
    get-user.ts
    update-user.ts
  domain/
    user.ts
    user-policy.ts
  repository/
    user-repo.ts
    user-query.ts
  jobs/
    sync-user-analytics.ts
  tests/
    unit/
    integration/
```

Ý nghĩa từng phần:
- `api/`: điểm vào từ HTTP/RPC.
- `service/`: use cases, orchestration.
- `domain/`: business rules, invariants.
- `repository/`: data access.
- `jobs/`: xử lý async/background.
- `tests/`: test bám theo module.

### 5.1 Rule rất quan trọng
- Không import chéo tùy tiện giữa các module.
- Nếu module A cần hành vi của module B, đi qua app/composition layer hoặc public contract rõ ràng.
- Không tạo shared util chỉ vì đang lười copy 15 dòng code; chỉ trích xuất khi có giá trị thực.

---

## 6. File chỉ dẫn cho AI

### 6.1 `AGENTS.md`
Đây là file agent phải đọc đầu tiên.
Nó trả lời:
- repo này chạy thế nào
- được sửa gì, không được sửa gì
- test nào phải chạy
- kiến trúc boundary là gì
- tiêu chuẩn hoàn thành là gì

### 6.2 `CLAUDE.md`
Đây là file chỉnh hành vi.
Mục tiêu:
- không đoán bừa
- không overbuild
- không sửa lan
- luôn biến task thành mục tiêu verify được

### 6.3 `docs/architecture/*`
Đây là nơi ngăn AI “tự thiết kế lại hệ thống”.

Tối thiểu nên có:
- `system-overview.md`
- `api-boundaries.md`
- `scaling-assumptions.md`
- `db-decisions.md`

### 6.4 `docs/decisions/*`
Ghi ADR ngắn cho các quyết định như:
- tại sao dùng Postgres thay vì Mongo
- tại sao cache theo key pattern này
- tại sao jobs đi qua queue thay vì inline
- tại sao chưa tách microservice

---

## 7. Workflow chuẩn cho AI làm feature

### 7.1 Bước 1: đọc context bắt buộc
AI phải đọc theo thứ tự:
1. `AGENTS.md`
2. tài liệu architecture liên quan
3. module liên quan
4. test hiện có liên quan

### 7.2 Bước 2: viết plan ngắn trước khi code
Plan phải có:
- scope
- assumption
- file sẽ sửa
- risk
- test strategy
- perf/db impact

Nếu task lớn, lưu plan vào `.hermes/plans/` hoặc `docs/plans/`.

### 7.3 Bước 3: checklist trước khi implement
AI phải tự hỏi:
- feature này read-heavy hay write-heavy?
- có chạm schema DB không?
- có thể tạo N+1 query không?
- có cần index không?
- có cần async/background processing không?
- có cần idempotency không?
- có hot path nào bị ảnh hưởng không?
- có cần metrics/log/trace mới không?

### 7.4 Bước 4: implement theo lát nhỏ
- viết test trước nếu có thể
- sửa nhỏ nhất để pass
- không đổi file ngoài scope
- không thêm abstraction speculative

### 7.5 Bước 5: verify
Tối thiểu:
- lint
- typecheck
- unit test module bị ảnh hưởng
- integration test nếu đổi API/repository
- migration check nếu đổi schema

### 7.6 Bước 6: review gate
Trước khi merge, ít nhất phải qua 4 câu hỏi:
- Spec đã đúng chưa?
- Boundary có bị vỡ không?
- Perf/DB có bị bỏ sót không?
- Logging/observability có đủ không?

---

## 8. Workflow chuẩn cho AI fix bug

### 8.1 Reproduce trước
Không fix bug bằng suy đoán.

### 8.2 Viết regression test
Nếu bug nằm ở lớp có thể test được, phải có test fail trước khi fix.

### 8.3 Xác định root cause
Không chỉ vá triệu chứng.

### 8.4 Fix tối thiểu
- không refactor unrelated code
- không cleanup tràn lan
- không “nhân tiện” đổi kiến trúc

### 8.5 Verify
- test bug path pass
- test cũ không vỡ
- có note ngắn về nguyên nhân gốc

---

## 9. Anti-pattern phổ biến của AI cần chặn

### 9.1 Overengineering
Dấu hiệu:
- tạo 4 lớp abstraction cho 1 use case đơn giản
- thêm config cho thứ chưa ai cần
- tách service quá sớm

Rule:
- không tạo abstraction nếu chưa có ít nhất 2 trường hợp dùng thực.

### 9.2 Scope creep
Dấu hiệu:
- sửa luôn formatting, rename unrelated, cleanup unrelated
- tiện tay đổi kiến trúc

Rule:
- mọi changed line phải trace về yêu cầu hiện tại.

### 9.3 Ignoring scale assumptions
Dấu hiệu:
- query đúng nhưng không index
- trả full list không pagination
- việc nặng chạy inline trong request
- cache không có invalidation strategy

Rule:
- mọi thay đổi trên hot path phải qua performance checklist.

### 9.4 Blind DB usage
Dấu hiệu:
- join/query lớn không giải thích
- thêm cột/index/migration không nói lock impact
- transaction quá rộng

Rule:
- mọi thay đổi DB phải có rationale ngắn + rollback consideration.

---

## 10. Performance và scale checklist bắt buộc

Dùng checklist này cho mọi feature/API quan trọng.

### 10.1 Load profile
- expected QPS là bao nhiêu?
- concurrent users là bao nhiêu?
- read/write ratio là gì?
- endpoint nào là hot path?

### 10.2 Application layer
- request có làm việc nặng inline không?
- có chặn event loop/thread pool quá lâu không?
- có timeout hợp lý không?
- có retry an toàn không?
- có cần idempotency key không?

### 10.3 Database layer
- query count mỗi request là bao nhiêu?
- có N+1 query không?
- có cần index mới không?
- có full scan không?
- có pagination chưa?
- transaction có quá rộng không?
- migration có gây lock lâu không?

### 10.4 Cache layer
- có đáng cache không?
- TTL bao lâu?
- invalidation strategy là gì?
- stale data có chấp nhận được không?

### 10.5 Async/queue
- có việc nào nên đẩy qua queue không?
- retry policy là gì?
- dead-letter handling thế nào?
- backpressure xử lý ra sao?

### 10.6 Observability
- có log quan trọng chưa?
- có metrics chưa?
- có trace/span cho critical path chưa?
- deploy xong đo bằng gì?

---

## 11. Database decision framework cho AI

Khi agent đụng vào database, nó phải trả lời được ít nhất:
- bảng nào bị ảnh hưởng?
- read path nào đổi?
- write path nào đổi?
- query nào nằm trên critical path?
- index nào cần thêm/sửa?
- migration forward/backward tương thích không?
- có cần data backfill không?
- có cần rollout từng bước không?

### 11.1 Migration policy khuyến nghị
- migration phải review được
- migration lớn cần note lock risk
- thay đổi phá vỡ tương thích nên làm theo nhiều bước:
  1. add schema mới
  2. dual write/read compatibility
  3. backfill
  4. cutover
  5. cleanup

---

## 12. Definition of Done cho AI-generated changes

Một task chỉ được coi là hoàn thành khi:
- đúng yêu cầu
- đúng boundary kiến trúc
- test pass
- không introduce regression rõ ràng
- perf/db implications đã được nghĩ qua nếu liên quan
- log/metrics đủ để theo dõi nếu thay đổi quan trọng
- diff không có unrelated changes

---

## 13. Rule set ngắn gọn nên áp dụng cho mọi repo

1. Mọi repo đều có `AGENTS.md`.
2. Mọi repo đều có `CLAUDE.md`.
3. Mọi task vừa và lớn đều phải có plan ngắn trước khi code.
4. Mọi bug cần regression test nếu có thể.
5. Mọi thay đổi chạm DB phải qua DB/perf checklist.
6. Không cross-feature import tùy tiện.
7. Không speculative abstraction.
8. Không sửa ngoài scope.
9. Mọi thay đổi phải verify bằng lint/typecheck/test.
10. Mọi hot path cần observability tối thiểu.

---

## 14. Cách triển khai bộ chuẩn này vào repo khác

### Phase 1: đặt guardrails
Copy sang repo đích:
- `AGENTS.md`
- `CLAUDE.md`
- `docs/workflows/*`

### Phase 2: thêm tài liệu kiến trúc tối thiểu
Tạo:
- `docs/architecture/system-overview.md`
- `docs/architecture/api-boundaries.md`
- `docs/architecture/scaling-assumptions.md`
- `docs/architecture/db-decisions.md`

### Phase 3: chuẩn hóa structure
Refactor dần về:
- `app/`
- `modules/`
- `shared/`
- `contracts/`
- `types/`

### Phase 4: CI hóa rule
Bật bắt buộc:
- lint
- typecheck
- unit/integration test
- migration checks nếu có

### Phase 5: review template và ADR
- dùng ADR cho các quyết định lớn
- thêm PR template/checklist để ép tuân thủ

---

## 15. Khuyến nghị thực chiến

### 15.1 Nên bắt đầu từ đâu
Nếu repo đang lộn xộn, đừng refactor toàn bộ ngay. Làm theo thứ tự:
1. thêm `AGENTS.md`
2. thêm `CLAUDE.md`
3. thêm architecture docs ngắn
4. thêm workflow docs
5. chuẩn hóa module boundaries dần theo feature mới và bugfix mới

### 15.2 Khi nào tách microservice
Chỉ cân nhắc khi có dấu hiệu rõ:
- team ownership tách biệt bền vững
- scale profile rất khác nhau
- deployment cadence khác nhau
- runtime/resource profile khác nhau
- boundary domain đủ ổn định

Nếu chưa có, modular monolith thường tốt hơn.

### 15.3 AI không thay thế kiến trúc sư
AI có thể:
- triển khai nhanh
- review checklist nhanh
- phát hiện inconsistency
- sinh docs/template

AI không nên tự ý:
- đổi architecture tier
- chọn DB/queue/cache strategy lớn mà không có context
- tối ưu quá sớm

---

## 16. Bộ tài liệu đi kèm trong repo template này

Repo này đi kèm:
- `templates/AGENTS.md`
- `templates/CLAUDE.md`
- `templates/docs/architecture/*`
- `templates/docs/workflows/*`

Cách dùng:
1. copy các file template sang repo mục tiêu
2. sửa phần placeholder theo stack thực tế
3. đưa vào CI và PR review
4. yêu cầu mọi agent đọc `AGENTS.md` trước khi sửa code

---

## 17. Mẫu checklist review nhanh cho maintainer

Trước khi chấp nhận code do AI viết, hỏi nhanh:
- Nó có đúng scope không?
- Nó có đụng file ngoài vùng cần thiết không?
- Nó có tạo abstraction thừa không?
- Nó có nghĩ tới DB/index/query count chưa?
- Nó có nghĩ tới cache/queue/timeouts chưa?
- Nó có test đủ chưa?
- Sau deploy mình biết đo gì để phát hiện lỗi không?

Nếu 1 trong các câu trên chưa rõ, chưa nên merge.

---

## 18. Kết luận

AI code nhanh chỉ hữu ích khi repo có cấu trúc và guardrails đủ mạnh.
Bộ chuẩn này không cố biến mọi repo thành giống hệt nhau; nó tạo một khung tối thiểu để:
- AI dễ đọc
- người dễ review
- feature dễ ship
- bug dễ fix
- hệ thống bớt vỡ khi scale

Đây nên được xem là operating system cho AI-assisted software development, không chỉ là một file hướng dẫn.
