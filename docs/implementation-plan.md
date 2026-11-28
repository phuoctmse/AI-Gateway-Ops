# Implementation Plan — AI Gateway Ops (6 phase)

> **Mục đích:** lộ trình build theo **milestone** cho cả 6 phase — làm ra cái gì, build theo
> thứ tự nào, thế nào là "xong", phải bảo vệ câu hỏi gì. Là tài liệu requirement/lộ trình
> duy nhất cho mọi phase.
>
> **Nguồn sự thật:** [PROJECT.md](../PROJECT.md) (stack, ràng buộc, roadmap, ghi chú quyết định).
> Lý do chọn stack nằm ở đó — file này link sang, không chép lại. Lệch nhau thì PROJECT.md đúng.

## Quy ước

- **Mức milestone, không phải lời giải.** Không code, không snippet config, không lệnh cụ thể,
  không chốt hộ thiết kế — bạn tự thiết kế và implement (CLAUDE.md, ranh giới hỗ trợ). Chỗ
  PROJECT.md chưa chốt ghi "user quyết khi làm", có thể kèm option + trade-off ngắn.
- **Build trước, tra cứu đúng lúc.** *Khái niệm mới gặp ở đây* = thứ tra **lúc đang làm**
  milestone đó, không phải danh sách học trước. Đang đọc tài liệu mà không có file nào mở để áp
  dụng ngay → dừng, quay về build.
- **Thứ tự milestone = thứ tự build**, từ nhỏ nhất chạy được rồi mở rộng. Mỗi milestone có kết
  quả **kiểm chứng được** (gọi/nhìn/đo được, không phải "đã viết xong file").
- **Phase "xong" = demo được, chạy được** + trả lời được câu hỏi nghiệm thu.
- **Chống phình scope:** không nhãn = bắt buộc; `[stretch]` = bỏ không ảnh hưởng phase sau. Ý
  tưởng mới giữa phase → ghi vào "Quyết định chờ chốt", không tự nhét vào milestone.
- **Không ghi tiến độ ở đây** (nằm ở `claude-progress.txt`). Chỉ cập nhật file này khi chốt một
  quyết định hoặc đổi scope.
- **Thiết kế cho phase 6 từ phase 2:** phần phụ thuộc môi trường (endpoint, cách inject secret,
  storage, registry...) tách ra values/config — xem ghi chú local-first trong PROJECT.md.

## Tổng quan

| Phase | Mục tiêu một dòng | Mục JD cover chính | Phụ thuộc |
|---|---|---|---|
| 1 | Gateway chạy bằng Docker Compose, route 3 provider, virtual key theo team | Nginx, Redis, Docker, LiteLLM, Claude/OpenAI/+1, TLS, reverse proxy, Bash | — |
| 2 | Hệ thống đó trên K8s local qua Helm + GitLab CI; cuối phase: `GatewayTeam` CRD + Go controller | Kubernetes, GitLab CI (Go = điểm cộng ngoài JD) | 1 |
| 3 | Metrics, trace, alert; usage/audit event qua Kafka vào audit store có retention | Prometheus, Grafana, OTel, Langfuse, Kafka, audit logging | 2 |
| 4 | Secret store + rotation, Trivy gate, audit log access control/immutability | Secrets mgmt, access control, hardening, DevSecOps | 2, 3 |
| 5 | Incident-Triage Agent nhận alert, ChatOps, cost dashboard | AI Fluency, incident handling, cost control | 3 (nên xong 4) |
| 6 | Terraform lên AWS: 6a emulator, 6b AWS thật ngắn hạn rồi destroy | AWS, Terraform, cost control, Secrets Manager | 1–5 (CRD không bắt buộc) |

---

## Phase 1 — Core gateway (Docker Compose local)

**Mục tiêu.** AI gateway đứng giữa client nội bộ và các LLM provider, chạy bằng một lệnh trên
máy trắng, và bạn giải thích được từng mảnh tồn tại để làm gì. Phase 1 mơ hồ chỗ nào thì phase
sau kế thừa sự mơ hồ đó.

**Trong phạm vi.** F1 gateway LiteLLM · F2 route Claude + OpenAI + 1 provider thứ 3 · F3 Nginx
reverse proxy phía trước · F4/F5 Redis và Postgres (tự tìm ra LiteLLM dùng mỗi cái vào việc gì)
· F6 virtual key theo team qua `seed-keys.sh` chạy một lần, seed 3 team · F7 Docker Compose.
Phi chức năng: TLS + reverse proxy đúng bài (NF1) · fail có hành vi xác định (NF2) · không
hardcode/commit key thật (NF3) · reproducible từ máy trắng (NF4) · giải thích được mọi lựa chọn (NF5).
**Ngoài phạm vi:** K8s/Helm/CI/CRD (2) · observability, Kafka, audit log (3) · secret store,
Trivy (4) · agent, ChatOps (5) · AWS/Terraform (6).

**Deliverables.** Compose stack · config LiteLLM 3 provider · `seed-keys.sh` · Nginx có TLS ·
mẫu biến môi trường (không key thật) · README chạy từ máy trắng + bảng hành vi lỗi.

**Milestones**
- **M1.1 — Datastore sống và bền.** Postgres + Redis healthy; dữ liệu Postgres còn sau restart.
  *Khái niệm mới:* healthcheck, thứ tự khởi động service, volume, network nội bộ Compose.
- **M1.2 — LiteLLM gọi được 1 provider.** Một request gọi thẳng LiteLLM nhận câu trả lời thật.
  *Khái niệm mới:* OpenAI-compatible schema, master key, cách trỏ tới provider key qua env.
- **M1.3 — Đủ 3 provider + hành vi khi lỗi.** Gọi được cả 3; có retry/fallback/timeout, kiểm
  chứng được một ca fallback thật.
  *Khái niệm mới:* error code provider (401/429/5xx/529, `retry-after`), retry vs fallback,
  timeout, streaming SSE.
- **M1.4 — Virtual key theo team.** Script tạo key cho 3 team; chạy lần 2 không tạo trùng; key
  team gọi được, key rác bị từ chối.
  *Khái niệm mới:* virtual key vs provider key, key-management API của LiteLLM, idempotency.
- **M1.5 — Nginx + TLS phía trước.** Client chỉ gọi được qua Nginx bằng HTTPS; LiteLLM,
  Postgres, Redis không expose ra host.
  *Khái niệm mới:* reverse proxy, TLS termination, cert tự ký, timeout/buffering với streaming,
  port nội bộ vs expose; TCP/IP, HTTP/HTTPS học ngay tại đây.
- **M1.6 — E2E + bảng hành vi lỗi.** Clone → điền env → một lệnh → gọi được; chạy thử từng ca
  lỗi, ghi kết quả thật vào README. *Khái niệm mới:* không — ráp lại M1.1–M1.5.

**Nghiệm thu.** Demo: dựng stack từ đầu, gọi cả 3 provider qua HTTPS bằng key một team; key sai
bị chặn; một provider "chết" thì request được xử lý đúng cách bạn thiết kế. Câu hỏi hiểu:
1. Client muốn gọi Claude cần gì trong tay, gửi tới đâu, format nào?
2. Đường đi đầy đủ của một request thành công: mọi chặng, mỗi chặng đọc/ghi gì.
3. Key sai · provider 429 · 500 · timeout · Redis chết · Postgres chết — client thấy gì, hệ thống làm gì?
4. Cái gì là state bền (mất = hỏng), cái gì chỉ là cache (mất = chậm)?
5. TLS terminate ở đâu, vì sao? `seed-keys.sh` ghi key vào đâu, LiteLLM đọc ra từ đâu?
6. Thêm provider thứ 4 sửa những gì? Vì sao Compose mà chưa K8s — lý do kỹ thuật, không phải "cho dễ".

**Câu hỏi phỏng vấn phải bảo vệ**
- Vì sao LiteLLM thay vì tự viết proxy; vì sao Nginx đứng trước thay vì gọi thẳng?
- Redis chết mất gì; Postgres là SPOF ở phase 1 — chấp nhận được không, phase sau xử lý sao?
- `seed-keys.sh` hardcode 3 team — vì sao tạm được ở phase 1 nhưng bất tiện ngay khi lên K8s?
  (tự nghĩ trước, rồi đối chiếu ghi chú `GatewayTeam` CRD trong PROJECT.md)
- TLS ở local làm thật hay bỏ qua — quyết thế nào, vì sao?

**Quyết định chờ chốt.** Provider thứ 3 — user quyết ở M1.3. JD liệt kê MiniMax/Alibaba; tiêu
chí phụ: LiteLLM hỗ trợ sẵn, chi phí/free tier, đăng ký được từ Việt Nam.

**Dịch vụ cần bật.** Nginx, LiteLLM, Postgres, Redis — nhẹ, khoảng ≤1 GB RAM.

---

## Phase 2 — K8s local + Helm + GitLab CI (+ `GatewayTeam` CRD)

**Mục tiêu.** Hệ thống phase 1 chạy trên K8s local, mỗi service một Helm chart dùng được cho cả
local lẫn EKS, có pipeline GitLab CI cơ bản. Milestone cuối: thay `seed-keys.sh` bằng
`GatewayTeam` CRD + Go controller (lý do: ghi chú CRD trong PROJECT.md).

**Trong phạm vi.** Cluster local · manifest tay → Helm chart per service · values tách môi
trường · pipeline CI cơ bản (build, push, deploy vào cluster local) · CRD + controller.
**Ngoài phạm vi:** EKS/Terraform (6) · Trivy gate (4 — phase này chỉ dựng khung pipeline để
phase 4 gắn stage) · observability (3).

**Deliverables.** Cluster tái tạo được · chart cho LiteLLM, Nginx/ingress, Postgres, Redis (tự
viết hay chart cộng đồng — user quyết) · values local · pipeline chạy xanh · CRD + controller + chart.

**Milestones**
- **M2.1 — LiteLLM trên cluster bằng manifest tay.** Pod LiteLLM gọi được từ trong cluster.
  *Khái niệm mới:* Pod → Deployment → Service, ConfigMap/Secret khi cần đưa config vào, probe.
- **M2.2 — Đủ stack trong cluster.** Postgres, Redis, Nginx/ingress vào cluster; host gọi được
  qua HTTPS như phase 1; xoá Pod Postgres không mất key.
  *Khái niệm mới:* StatefulSet/PVC/StorageClass, Ingress hoặc Gateway API, DNS nội bộ cluster.
- **M2.3 — Đóng gói Helm.** Gỡ manifest tay, cài lại bằng Helm ra kết quả tương đương; đổi môi
  trường chỉ cần sửa values.
  *Khái niệm mới:* chart/template/values, release, upgrade/rollback, cái gì nên template hoá.
- **M2.4 — `seed-keys.sh` chạy trong cluster (cầu nối).** Key 3 team được tạo bên trong cluster,
  không chạy tay từ máy. Đây là trạng thái "đủ dùng" nếu CRD bị lùi.
  *Khái niệm mới:* Job, Helm hook (nếu dùng).
- **M2.5 — CI build + push.** Push code → image build và lên registry; một stage chạy được mới
  thêm stage. *Khái niệm mới:* stage/job, CI variable masked/protected, tag image theo commit.
- **M2.6 — CI deploy vào cluster local.** Merge vào main → bản mới chạy trong cluster, không thao
  tác tay. *Khái niệm mới:* GitLab runner, credential deploy cho CI, Helm từ pipeline.
- **M2.7 — `GatewayTeam` CRD + Go controller** (điểm cộng ngoài JD). Chia nhỏ:
  1. CRD tối thiểu + controller chỉ log khi resource được tạo/sửa/xoá (hello world operator).
  2. Tạo/sửa `GatewayTeam` → virtual key trong LiteLLM được tạo/cập nhật.
  3. Xoá → key bị thu hồi; xoá key bằng tay trong LiteLLM → controller tạo lại (reconcile liên
     tục, không phải one-shot).
  4. Status phản ánh trạng thái thật; có test (envtest/cluster thật); deploy qua Helm;
     `seed-keys.sh` nghỉ hưu.

  *Khái niệm mới:* CRD schema, controller-runtime (manager, reconciler, watch), reconcile
  idempotent, finalizer, status subresource, RBAC cho controller, envtest.

> **Lùi CRD:** nếu quá tải, M2.7 lùi sau phase 5 — không phase nào phụ thuộc nó; trong lúc chờ,
> M2.4 vẫn chạy. Phase 2 coi là xong khi M2.1–M2.6 đạt.

**Nghiệm thu.** Demo: dựng cluster từ đầu, cài bằng Helm, gọi gateway như phase 1; sửa code →
pipeline tự build và deploy; (nếu có M2.7) `kubectl apply` team mới → gọi được bằng key team đó,
xoá team → key mất hiệu lực. Câu hỏi hiểu:
1. Request từ host vào tới Pod LiteLLM đi qua những lớp mạng nào của K8s?
2. Pod Postgres bị xoá thì dữ liệu nằm đâu, vì sao không mất?
3. Cái gì trong chart phụ thuộc môi trường và sẽ đổi khi lên EKS?
4. CI lấy quyền deploy bằng cách nào; credential nằm đâu, ai đọc được?
5. (M2.7) Cho một ví dụ drift mà chỉ reconcile loop tự sửa được, script one-shot thì không.

**Câu hỏi phỏng vấn phải bảo vệ**
- kind vs k3d (lựa chọn của bạn) — vì sao, khác EKS thật ở đâu?
- Tự viết chart vs chart cộng đồng cho Postgres/Redis; rollback release hỏng thế nào?
- Vì sao operator pattern thay vì Terraform/script; controller crash giữa chừng thì sao?
- Go không có trong JD — vì sao vẫn chọn làm?

**Quyết định chờ chốt**
- **kind hay k3d** — kind gần upstream, phổ biến trong test; k3d nhẹ, có sẵn LB/registry tiện,
  và gần EKS-trên-Floci (k3s) ở phase 6a.
- **CI deploy vào cluster local** — (a) self-hosted runner trên máy: đơn giản, thấy cluster trực
  tiếp, máy phải bật khi pipeline chạy; (b) GitLab Agent for K8s: mô hình pull, không lộ
  kubeconfig, gần production, thêm một thành phần; (c) CI chỉ build/push: ít phụ thuộc nhất,
  yếu cho câu chuyện CD.
- **GitLab SaaS hay self-host; registry nào** — self-host GitLab rất nặng RAM cho máy local.
- **Lớp ingress** — Nginx Deployment sau Service / Ingress controller nền Nginx / Gateway API.
  Kiểm tra trạng thái bảo trì controller lúc chọn (ingress-nginx cộng đồng đã công bố ngừng phát triển).
- Spec `GatewayTeam` (budget, model được phép, rate limit...) — user thiết kế ở M2.7.

**Dịch vụ cần bật.** Cluster + stack phase 1 (+ runner nếu self-host): ~3–4 GB RAM. Self-host
GitLab thêm vài GB.

---

## Phase 3 — Observability + Kafka + audit log

**Mục tiêu.** Nhìn thấy được hệ thống: metrics, dashboard, trace LLM, alert có người/agent nhận.
Mỗi request sinh một usage/audit event qua Kafka vào audit store có retention. Alert ở đây là
trigger cho agent phase 5.

**Trong phạm vi.** Prometheus + Grafana · alert rules + Alertmanager · Langfuse · OTel · Kafka
self-host trên K8s · gateway publish usage/audit event mỗi request (team/key, model, tokens,
cost, latency, status) qua callback LiteLLM (cơ chế cụ thể verify khi làm) · consumer
audit-log writer → audit store · schema + retention policy.
**Ngoài phạm vi:** access control/immutability của audit log (4 — retention là vòng đời dữ
liệu, access control là quyền; xem ghi chú audit trong PROJECT.md) · cost aggregator + dashboard
(5) · agent tiêu thụ alert (5).

**Vì sao Kafka** (để bảo vệ, không phải lặp stack): cần log bền có retention + replay; nhiều
consumer group độc lập (audit writer phase 3, cost aggregator phase 5) đọc cùng luồng không ảnh
hưởng nhau; tách hot path gateway khỏi audit storage. Redis Streams nhẹ hơn nhưng yếu về
retention/replay dài hạn; ghi thẳng DB trong request path thì gateway chậm/hỏng theo DB và mỗi
consumer mới phải đụng vào gateway.

**Deliverables.** Chart monitoring · dashboard Grafana · alert rules · Langfuse nhận trace ·
Kafka trong cluster · producer + audit-log writer · tài liệu schema event + retention policy.

**Milestones**
- **M3.1 — Prometheus scrape gateway.** Thấy metrics LiteLLM/Nginx; query được "req/s và tỷ lệ
  lỗi theo model". *Khái niệm mới:* scrape target/ServiceMonitor, counter/gauge/histogram,
  PromQL học bằng câu hỏi thật. Verify khi làm: metrics nào của LiteLLM có ở bản open-source.
- **M3.2 — Một dashboard Grafana.** Traffic, lỗi, latency p95, token theo team; dashboard được
  provision dạng code. *Khái niệm mới:* datasource, panel, variable, dashboard-as-code.
- **M3.3 — Một alert rule → Alertmanager → kênh nhận.** Gây lỗi giả (provider trả 5xx) → alert
  fire → tới Slack/webhook; hết lỗi → resolve. Chạy được mới thêm rule.
  *Khái niệm mới:* rule (`for`, label, severity), routing/grouping, receiver webhook (cửa vào
  cho agent phase 5).
- **M3.4 — Trace LLM vào Langfuse.** Mỗi request có trace: model, token, cost, latency, team.
  *Khái niệm mới:* callback LiteLLM, trace/generation của Langfuse, vì sao Langfuse nặng.
- **M3.5 — OpenTelemetry.** Trace xuyên Nginx → LiteLLM thấy được ở một backend; dùng
  instrumentation có sẵn. *Khái niệm mới:* OTel collector, context propagation, OTLP.
- **M3.6 — Kafka sống trong cluster.** Produce/consume tay được; restart broker không mất
  message. *Khái niệm mới:* broker, topic, partition, replication, retention, KRaft.
- **M3.7 — Gateway publish event.** Mỗi request đúng một event, đủ trường đã thiết kế; Kafka
  chết thì request client vẫn chạy (đo, đừng đoán).
  *Khái niệm mới:* producer ack/retry, delivery semantics, versioning schema, callback async.
- **M3.8 — Audit-log writer + retention.** Dừng consumer rồi bật lại → bắt kịp, không mất
  event; retention policy có hiệu lực thật.
  *Khái niệm mới:* consumer group, offset commit, at-least-once + idempotent write.
- **M3.9 — Replay** `[stretch]`. Consumer group mới dựng lại dữ liệu từ Kafka — bằng chứng cho
  lý do chọn Kafka. *Khái niệm mới:* offset reset, giới hạn replay khi retention đã dọn.

**Nghiệm thu.** Demo: tải nhỏ → dashboard nhảy số; provider lỗi → alert fire rồi resolve; mở
một request trong Langfuse và truy vết đúng request đó trong audit store; tắt audit writer, gửi
request, bật lại → không mất event. Câu hỏi hiểu:
1. Metrics, trace, log, audit event khác nhau thế nào, mỗi loại trả lời câu hỏi gì?
2. Event đi từ gateway tới audit store qua chặng nào; mất ở chặng nào thì sao?
3. Kafka chết / audit store chết thì gateway và client bị gì?
4. Retention của audit log là bao lâu, dựa trên lý do gì, thực thi ở đâu?

**Câu hỏi phỏng vấn phải bảo vệ**
- Kafka vs Redis Streams vs ghi thẳng DB; có cần exactly-once không?
- Partition key của topic usage là gì, ảnh hưởng thứ tự event thế nào?
- Langfuse và Prometheus chồng nhau chỗ nào, vì sao cần cả hai; rủi ro cardinality label theo team/key?
- Alert theo triệu chứng hay nguyên nhân; chống flapping thế nào?

**Quyết định chờ chốt**
- **Chart/operator Kafka** — chọn khi vào phase 3. Operator: quản lý topic/user declarative,
  thêm CRD và RAM; chart thường: nhẹ hơn, tự quản nhiều hơn. Kiểm tra license/bảo trì lúc chọn.
- **Audit store** — Postgres riêng, object storage, hay store khác; nếu muốn lấp gap JD thì
  đây là chỗ tự nhiên cho MongoDB hoặc Elasticsearch (xem Gap).
- **Cơ chế publish từ LiteLLM** — custom callback / integration có sẵn / đọc log; verify ở M3.7.
- **Backend trace OTel** (Langfuse nhận OTLP, backend riêng, hay cả hai); chart monitoring gộp
  hay lẻ; kênh nhận alert (Slack hay webhook trước).

**Dịch vụ cần bật.** Phase nặng nhất ở local: Langfuse (kèm ClickHouse, Postgres, Redis, object
storage) + Kafka + Prometheus/Grafana cùng lúc có thể vượt 8 GB RAM. Làm theo cụm: M3.1–M3.3 →
M3.4–M3.5 → M3.6–M3.9, tắt cụm không dùng; chỉ bật hết khi demo nghiệm thu.

---

## Phase 4 — Security (phần làm được local)

**Mục tiêu.** Không còn secret trong git/values, rotation diễn tập được, pipeline chặn image có
lỗ hổng nghiêm trọng, audit log chỉ đúng người đọc/ghi và không sửa lén được.

**Trong phạm vi.** Secret store self-host + inject vào workload · rotation runbook + diễn tập ·
Trivy (image + dependency) gắn vào pipeline phase 2 thành gate · audit log access control +
immutability · hardening ở mức stretch.
**Ngoài phạm vi:** AWS Secrets Manager thật, Terraform, cost-control (6) · SIEM/ELK đầy đủ (xem
Gap) · chứng nhận ISO 27001.

**Deliverables.** Secret store trong cluster · chart không còn secret trong values · runbook
rotation (master key, provider key, DB password) · stage Trivy với ngưỡng rõ ràng · cơ chế access
control + immutability cho audit store · threat model ngắn.

**Milestones**
- **M4.1 — Một secret đi qua secret store.** Chuyển đúng một secret (vd master key LiteLLM)
  sang secret store; Pod vẫn chạy; secret không còn trong git.
  *Khái niệm mới:* secret store vs K8s Secret (base64 ≠ mã hoá), cách inject (env, file,
  operator đồng bộ), encryption at rest.
- **M4.2 — Hết secret trong git.** Mọi secret đi qua secret store; quét lịch sử git sạch.
  *Khái niệm mới:* secret scanning, quyền đọc secret theo service account.
- **M4.3 — Rotation runbook + diễn tập.** Rotate provider key và master key theo runbook, client
  không gián đoạn (hoặc gián đoạn được đo và ghi lại).
  *Khái niệm mới:* overlap window/dual key, reload config vs restart Pod, runbook vận hành.
- **M4.4 — Trivy gate.** Pipeline fail khi vượt ngưỡng đã chọn; có cách ghi ngoại lệ kèm lý do
  và hạn. *Khái niệm mới:* CVE/severity, base image tối giản, SBOM, exception có kiểm soát.
- **M4.5 — Audit log access control.** Chỉ audit writer ghi được, chỉ vai trò được phép đọc;
  gateway và người vận hành thường không sửa/xoá được — kiểm chứng bằng thử thật.
  *Khái niệm mới:* least privilege, phân quyền tầng store + K8s RBAC, tách vai trò.
- **M4.6 — Audit log immutability.** Sửa lén một bản ghi thì bị chặn hoặc bị phát hiện.
  *Khái niệm mới:* append-only, tamper-evidence (hash chain/ký), WORM/object lock.
- **M4.7 — Hardening** `[stretch]`. NetworkPolicy, Pod non-root/read-only FS, TLS nội bộ; SAST là
  stretch tiếp theo. *Khái niệm mới:* NetworkPolicy, securityContext, Pod Security Standards.

**Nghiệm thu.** Demo: repo không chứa secret; rotate provider key trong khi đang gọi gateway;
image có CVE nghiêm trọng → pipeline đỏ; sửa bản ghi audit bằng tài khoản không quyền → bị chặn,
bằng đường tắt → bị phát hiện. Câu hỏi hiểu:
1. Secret đi từ đâu tới process LiteLLM; ai/cái gì đọc được nó dọc đường?
2. Secret store chết thì Pod đang chạy và Pod mới khởi động bị gì?
3. Ngưỡng Trivy của bạn là gì, vì sao không chặn mọi severity?
4. Retention (phase 3) và immutability (phase 4) có xung đột không — xoá dữ liệu quá hạn trong
   store "không sửa được" thế nào?

**Câu hỏi phỏng vấn phải bảo vệ**
- K8s Secret có an toàn không, vì sao cần secret store?
- Provider key bị lộ lúc 2 giờ sáng — làm gì, theo thứ tự nào?
- Vì sao security gate gắn ở phase 4 chứ không ngay khi dựng pipeline phase 2?
- Immutability chống ai — người ngoài, admin, hay chính bạn? Giới hạn của cơ chế đã chọn?

**Quyết định chờ chốt**
- **Secret store self-host** — chọn khi vào phase 4: (a) Vault/OpenBao: chuẩn công nghiệp,
  dynamic secret, nặng và phức tạp; (b) Infisical hoặc tương tự: dễ dùng, ít gặp trong phỏng vấn
  hơn; (c) Secrets Manager trên Floci + operator đồng bộ vào K8s: phase 6 chỉ đổi endpoint, nhưng
  phụ thuộc emulator (state/độ bền cần verify) và câu chuyện "self-host" yếu hơn; (d) Sealed
  Secrets/SOPS: mã hoá trong git, không phải store, rotation thủ công hơn.
- Ngưỡng Trivy + chính sách ngoại lệ; cơ chế immutability (phụ thuộc audit store phase 3).

**Dịch vụ cần bật.** Stack phase 2 + secret store + audit store; bật Kafka chỉ khi làm M4.5–M4.6.

---

## Phase 5 — Incident-Triage Agent + ChatOps + cost dashboard

**Mục tiêu.** Alert phase 3 tự kích hoạt agent điều tra, viết postmortem draft đạt tiêu chí, và
dừng ở draft chờ người approve. Hỏi cost/status/log bằng ngôn ngữ tự nhiên. Dashboard cost theo
team từ luồng usage event. Pattern: mục Agent Design Patterns trong PROJECT.md.

**Trong phạm vi.** Agent LangGraph theo Plan-Execute-Verify · Orchestrator-Workers ·
Evaluator-Optimizer · checkpoint guardrail · trigger từ Alertmanager · ChatOps (Slack và/hoặc
CLI) · consumer cost aggregator → cost dashboard.
**Ngoài phạm vi:** agent tự merge/apply thay đổi hạ tầng (guardrail cứng, CLAUDE.md) · agent
trên AWS (6) · fine-tune model.

**Deliverables.** Service agent trong cluster · tool chỉ-đọc (metrics, audit log, runbook) ·
postmortem template + rubric · luồng tạo draft · ChatOps client · cost aggregator + dashboard ·
tài liệu graph + guardrail.

**Milestones**
- **M5.1 — Một node LangGraph gọi gateway.** Agent gọi LLM qua chính gateway bằng virtual key
  riêng và trả lời một câu hỏi. *Khái niệm mới:* state/node/edge của LangGraph, agent là một
  "team" client của gateway; Python học lúc này nếu cần.
- **M5.2 — Alert kích hoạt agent.** Alertmanager fire → agent nhận payload và chạy.
  *Khái niệm mới:* webhook receiver, idempotency khi alert gửi lặp/grouping.
- **M5.3 — Plan-Execute-Verify với tool chỉ-đọc.** Lập kế hoạch, gọi tool (Prometheus, audit
  log, runbook), kiểm tra kết quả trước khi kết luận.
  *Khái niệm mới:* tool calling, giới hạn số vòng/chi phí, quyền chỉ-đọc cho tool.
- **M5.4 — Orchestrator-Workers.** Agent chính chia sub-task cho ≥2 worker và tổng hợp; thêm
  worker thứ 2 khi worker đầu ổn. *Khái niệm mới:* subgraph, fan-out/fan-in.
- **M5.5 — Evaluator-Optimizer.** Bước riêng chấm postmortem draft theo rubric (root cause,
  action item, timeline...) và yêu cầu viết lại nếu chưa đạt, có giới hạn số lần.
  *Khái niệm mới:* LLM-as-judge, rubric, điều kiện dừng.
- **M5.6 — Checkpoint guardrail.** Output cuối là postmortem draft và/hoặc draft MR; thử cho
  agent merge/apply và thấy bị chặn ở **tầng quyền**, không chỉ ở prompt.
  *Khái niệm mới:* human-in-the-loop/interrupt, scope token cho agent, defense in depth.
- **M5.7 — Cost aggregator.** Consumer group mới đọc topic usage phase 3, tổng hợp cost theo
  team/model/thời gian; không đụng gateway hay audit writer.
  *Khái niệm mới:* consumer group độc lập trên cùng topic, windowed aggregation.
- **M5.8 — Cost dashboard.** Cost theo team/model/ngày; đối chiếu với Langfuse/LiteLLM, lệch
  thì giải thích được. *Khái niệm mới:* đối soát số liệu nhiều nguồn.
- **M5.9 — ChatOps.** Hỏi "team X tiêu bao nhiêu tuần này", "gateway có đang lỗi không", nhận
  trả lời từ dữ liệu thật. Bắt buộc một kênh (CLI hoặc Slack), kênh còn lại `[stretch]`; bắt
  đầu bằng bot echo. *Khái niệm mới:* Slack app/event, phân quyền ai được hỏi gì.

**Nghiệm thu.** Demo end-to-end: sự cố giả → alert → agent điều tra (thấy worker chạy) →
evaluator trả về ít nhất một lần → draft xuất hiện chờ approve; cost dashboard thấy chi phí của
chính lần điều tra đó; hỏi ChatOps về cost/status. Câu hỏi hiểu:
1. Graph của agent: node nào, cạnh nào, khi nào dừng?
2. Guardrail chặn ở những tầng nào; prompt injection từ log/alert có làm agent vượt quyền không?
3. Mỗi incident tốn bao nhiêu token/cost, giới hạn bằng gì?
4. Cost dashboard lấy dữ liệu từ đâu, vì sao không query thẳng DB của LiteLLM?

**Câu hỏi phỏng vấn phải bảo vệ**
- Vì sao Orchestrator-Workers thay vì một agent làm hết; khi nào pattern này thừa?
- LLM-as-judge đáng tin không; evaluator và writer cùng model thì sao?
- Agent kết luận nhầm root cause — hậu quả gì, vì sao chấp nhận được với guardrail hiện tại?
- Vì sao agent phải gọi LLM qua gateway của chính mình?

**Quyết định chờ chốt.** ChatOps Slack hay CLI trước · draft MR trên GitLab hay chỉ file
postmortem, scope token của agent · store + công cụ hiển thị cost (tái dùng Grafana hay khác) ·
nơi lưu state/checkpoint của LangGraph.

**Dịch vụ cần bật.** Stack phase 2 + Prometheus/Alertmanager + Kafka + audit store + agent;
Langfuse khi cần xem trace agent. Gần mức nặng phase 3.

---

## Phase 6 — Migrate lên AWS (6a emulator → 6b AWS thật)

**Mục tiêu.** Tái tạo hệ thống bằng Terraform: chạy trọn trên emulator (chi phí 0), rồi apply
lên AWS thật ngắn hạn để lấy bằng chứng, rồi destroy. Đây là bằng chứng cost control + tái tạo
hạ tầng (ghi chú local-first trong PROJECT.md). Giới hạn Floci/AWS Emulator: xem ghi chú AWS
emulator trong PROJECT.md — không chép lại.

**Trong phạm vi.** Terraform (VPC, EKS, registry, IAM, Secrets Manager...) · secret store →
AWS Secrets Manager · GitLab CI deploy lên EKS · cost-control EventBridge + Lambda scale node
group theo lịch (không GitLab CI cron — lý do trong PROJECT.md) · tái dùng Helm chart với values AWS.
**Ngoài phạm vi:** managed service đắt (MSK/RDS/ElastiCache) · chạy AWS thật dài hạn · multi-region/HA.

**Deliverables.** Terraform + state backend · values AWS · pipeline deploy EKS · Lambda
cost-control + lịch · bằng chứng 6b (log, ảnh, cost report) · xác nhận destroy sạch.

**Milestones — 6a (emulator)**
- **M6.1 — Terraform tạo mạng trên Floci.** VPC/subnet/IAM tạo và huỷ được; plan lần 2 không
  còn thay đổi. *Khái niệm mới:* provider, resource, state, plan/apply/destroy, module, drift.
- **M6.2 — EKS + registry.** EKS (k3s trên Floci) lên, kubectl/Helm dùng được; image có đường
  vào registry (kiểm chứng giới hạn push ECR ghi trong PROJECT.md).
  *Khái niệm mới:* node group, IAM role cho node/Pod, ECR auth.
- **M6.3 — Chart cũ chạy trên EKS emulator.** Cài stack bằng chart phase 2, chỉ đổi values;
  chỗ phải sửa chart = nợ thiết kế, ghi lại. *Khái niệm mới:* storage/LB khác nhau giữa môi trường.
- **M6.4 — Secrets Manager.** Secret gateway lấy từ Secrets Manager; rotation qua Lambda theo
  runbook phase 4. *Khái niệm mới:* RotateSecret, Lambda rotation, IRSA/Pod Identity.
- **M6.5 — Cost-control.** EventBridge Scheduler kích Lambda scale node group theo lịch; bắt đầu
  bằng Lambda chỉ log đúng giờ. *Khái niệm mới:* Scheduler, IAM tối thiểu cho Lambda.
- **M6.6 — CI deploy lên EKS** không cấp credential AWS dài hạn cho runner (emulator không hỗ
  trợ cơ chế định dùng thì ghi lại, kiểm chứng ở 6b). *Khái niệm mới:* OIDC federation GitLab → AWS.
- **M6.7 — Đối chiếu bằng AWS Emulator** `[stretch]`. Chạy cùng Terraform, ghi khác biệt fidelity.

**Milestones — 6b (AWS thật, ngắn hạn)**
- **M6.8 — Chốt chặn chi phí trước khi apply.** Budget alert, giới hạn thời gian, checklist
  destroy sẵn. *Khái niệm mới:* AWS Budgets, chi phí cố định (control plane, NAT, LB) vs theo giờ.
- **M6.9 — Apply, demo, thu bằng chứng.** Hệ thống chạy trên AWS thật; demo rút gọn phase 1–5;
  cost-control scale node group thật; lưu bằng chứng.
- **M6.10 — Destroy và xác minh.** Không còn tài nguyên tính tiền; ghi chi phí thực tế 6b.

**Nghiệm thu.** Demo: từ state trống, Terraform dựng hạ tầng trên emulator, CI deploy chart,
gateway trả lời; lịch scale chạy; trình bày bằng chứng 6b (thời gian, chi phí, log) và bằng chứng
đã destroy. Câu hỏi hiểu:
1. Những gì phase 2–5 đổi khi lên AWS — đổi ở values hay phải sửa chart/code?
2. Emulator khác AWS thật ở đâu mà ảnh hưởng kết luận của bạn?
3. Vì sao EventBridge + Lambda thay vì GitLab CI cron? Scale node group về 0 còn tốn tiền gì?

**Câu hỏi phỏng vấn phải bảo vệ**
- Terraform state để đâu, khoá thế nào, lộ thì sao?
- Vì sao self-host Kafka trên EKS thay vì MSK — khi nào đổi ý?
- Kinh nghiệm AWS là production hay emulator — trả lời trung thực, kèm bằng chứng 6b.
- Chạy lâu dài trên AWS thì thay đổi gì đầu tiên?

**Quyết định chờ chốt.** Terraform state backend (local / S3 + lock / GitLab-managed) · xác
thực CI → AWS (OIDC, nhưng emulator chưa xác minh issuer ngoài, vs credential ngắn hạn cấp tay
cho riêng 6b) · region, loại/số node, thời lượng, ngân sách trần 6b · kết quả kiểm chứng Floci
(workload thật trên EKS, push ECR, OIDC issuer ngoài) quyết định bao nhiêu milestone chạy được
trên emulator.

**Dịch vụ cần bật.** Floci (EKS là k3s thật → nặng ngang cluster local) + stack tối thiểu để
demo; không chạy song song cluster phase 2. 6b không tốn RAM local, tốn tiền — giới hạn thời gian.

---

## Quyết định chờ user (gom theo phase)

| Phase | Quyết định | Ghi chú |
|---|---|---|
| 1 | Provider thứ 3 | JD liệt kê MiniMax/Alibaba |
| 2 | kind hay k3d | k3d gần EKS-trên-Floci (k3s) |
| 2 | CI deploy vào cluster local: self-hosted runner / GitLab Agent / chỉ build-push | |
| 2 | GitLab SaaS hay self-host; registry nào | self-host GitLab nặng RAM |
| 2 | Lớp ingress | kiểm tra trạng thái bảo trì controller |
| 2 | Spec `GatewayTeam`; làm M2.7 trong phase 2 hay lùi sau phase 5 | |
| 3 | Chart/operator Kafka | chọn khi vào phase 3 |
| 3 | Audit store | chỗ có thể gắn MongoDB/ELK |
| 3 | Cơ chế publish event từ LiteLLM | verify khi làm |
| 3 | Backend trace OTel; chart monitoring; kênh nhận alert | |
| 4 | Secret store self-host | có option Secrets Manager trên Floci |
| 4 | Ngưỡng Trivy + ngoại lệ; cơ chế immutability | |
| 5 | ChatOps kênh nào trước; draft MR hay file; scope token agent; store cost; state LangGraph | |
| 6 | State backend; xác thực CI → AWS; region/node/ngân sách/thời lượng 6b | |

## Gap so với JD (chưa nằm trong scope)

Mục JD bắt buộc chưa có trong stack đã chốt. **Không tự thêm vào scope** — user quyết; cột phải
chỉ là chỗ có thể gắn nếu muốn.

| Gap | Gợi ý chỗ gắn (nếu user muốn) |
|---|---|
| MySQL | Phase 3/5: store cho audit hoặc cost aggregator; hoặc chỉ chuẩn bị so sánh với Postgres khi phỏng vấn |
| MongoDB | Phase 3: audit store dạng document (schema event linh hoạt) |
| ELK | Phase 3: audit store/log search bằng Elasticsearch (hoặc OpenSearch) + Kibana; rất nặng RAM khi chạy cạnh Langfuse/Kafka |
| Tài liệu map ISO 27001 | Cuối phase 4 (hoặc sau phase 6): bảng map control (access control, logging, cryptography, change management...) → bằng chứng trong repo; chủ yếu là tài liệu |
