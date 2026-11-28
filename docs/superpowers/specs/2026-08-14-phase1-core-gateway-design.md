# Phase 1 — Core Gateway Design

Status: Approved (pending final written-spec review)
Date: 2026-08-14
Roadmap phase: 1 (xem PROJECT.md)

## Mục tiêu

LiteLLM proxy đứng sau Nginx, route request tới Claude (Anthropic), OpenAI, và
Alibaba DashScope (Qwen), với rate-limit theo virtual key (team/service), log
request vào Postgres, chạy toàn bộ qua Docker Compose local. Không tự viết
custom middleware cho rate-limit/logging/fallback — tận dụng tối đa tính năng
built-in của LiteLLM proxy, vì mục tiêu là vận hành một gateway thật, không
phải rebuild lại nó.

## Ngoài phạm vi (deferred sang phase sau)

- Custom audit-log callback ghi full request/response body (phase 3 —
  observability + audit log).
- Deploy K8s/Helm/GitLab CI (phase 2).
- Terraform IaC, AWS Secrets Manager (phase 6).
- `/team/new` (LiteLLM team object thật) — phase 1 chỉ gắn nhãn team qua
  `metadata`, không tạo team entity.
- Rate-limit/IP allowlist ở tầng Nginx — chỉ có 1 tầng rate-limit (LiteLLM +
  Redis) ở phase này.

## 1. Kiến trúc & Docker Compose

```
Client → Nginx (TLS termination, reverse proxy)  [expose ra host]
       → LiteLLM Proxy (routing, fallback, rate-limit, spend logging)  [internal only]
           ├─→ Redis    [internal only — rate-limit/budget counter]
           ├─→ Postgres [internal only — spend logs qua Prisma, built-in schema]
           └─→ Providers: Anthropic (Claude) / OpenAI / Alibaba DashScope (Qwen)

seed-keys (service riêng) → gọi LiteLLM /key/generate, chạy 1 lần rồi exit [internal]
```

5 service trong `docker-compose.yml`:

| Service | Port ra host | depends_on | Healthcheck / restart |
|---|---|---|---|
| `postgres` | không | — | `pg_isready` |
| `redis` | không | — | `redis-cli ping` |
| `litellm` | không (internal) | `postgres: service_healthy`, `redis: service_healthy` | HTTP GET `/health` |
| `seed-keys` | không | `litellm: service_healthy` | chạy 1 lần, `restart: "no"`, exit 0 khi xong |
| `nginx` | có (443) | `litellm: service_healthy` | — |

- Redis/Postgres không có `ports:` mapping — chỉ giao tiếp qua Docker network nội bộ bằng service name.
- `nginx` không phụ thuộc `seed-keys` — client gọi được ngay cả khi seed-keys đang chạy, vì virtual key được tạo qua API runtime, không cần restart `litellm`.
- Nginx: reverse proxy + TLS termination (self-signed cert cho local dev), không xử lý logic gateway/rate-limit.

## 2. Request/Response schema

**Wire format:** chuẩn OpenAI-compatible — `POST /v1/chat/completions`. LiteLLM tự
normalize response của Claude/OpenAI/Qwen về cùng format OpenAI
(`choices[].message`, `usage.prompt_tokens/completion_tokens`). Không tự thiết
kế schema riêng.

**Model alias (Router model group) — 3 `model_name` riêng biệt, KHÔNG gộp
chung** (gộp chung sẽ khiến Router load-balance ngẫu nhiên thay vì fallback
có thứ tự ưu tiên):

```yaml
model_list:
  - model_name: gateway-chat
    litellm_params:
      model: anthropic/claude-3-5-sonnet-...
      api_key: ...
      request_timeout: 30
      num_retries: 0
  - model_name: gateway-chat-openai
    litellm_params:
      model: openai/gpt-4o
      api_key: ...
      request_timeout: 30
      num_retries: 0
  - model_name: gateway-chat-qwen
    litellm_params:
      model: dashscope/qwen-max
      api_key: ...
      request_timeout: 45
      num_retries: 0

router_settings:
  fallbacks:
    - gateway-chat: [gateway-chat-openai, gateway-chat-qwen]
  allowed_fails: 1
  cooldown_time: 60

general_settings:
  redis_host: redis
  database_url: postgresql://...   # bật built-in spend logging qua Prisma
```

Client luôn gọi `model=gateway-chat`, không cần biết provider thật sự trả lời.

**Request tagging:** client có thể gửi `metadata: {"team": "..."}` trong
body — LiteLLM lưu nguyên vào cột `metadata` (JSON) của spend log. Convention
này được seed script dùng sẵn (xem mục 4), sẵn sàng cho audit ở phase 3.

**Logging schema (Postgres — built-in `LiteLLM_SpendLogs`, không tự tạo
bảng):** field chính: `request_id`, `api_key` (hashed), `model` (deployment
thật sự trả lời — cách biết fallback có kích hoạt hay không), `spend`,
`total_tokens`/`prompt_tokens`/`completion_tokens`, `startTime`/`endTime`,
`metadata`, `cache_hit`.

## 3. Timeout & fallback

- **Trigger fallback:** timeout (`request_timeout` per-deployment), lỗi 5xx
  từ provider, lỗi 429 từ chính provider (khác với 429 do LiteLLM tự chặn ở
  tầng virtual key). **Không fallback** trên lỗi 4xx do bad request (sẽ lặp
  lại y hệt ở deployment kế tiếp, không giải quyết được gì).
- **Không tự retry nhiều lần cùng 1 provider trước khi fallback:**
  `num_retries: 0` mỗi deployment — tránh cộng dồn latency (3 deployment ×
  nhiều retry = client chờ rất lâu mới nhận lỗi cuối).
- **Cooldown:** `allowed_fails: 1` + `cooldown_time: 60` — 1 lần fail là đủ để
  Router tạm bỏ qua deployment đó trong 60s, tránh liên tục dồn timeout vào
  provider đang có sự cố.
- **Với client:** fallback trong suốt — client nhận response thành công bình
  thường, không biết đã fallback. Field `model` trong spend log ghi lại
  deployment thực sự trả lời, dùng để truy vết khi điều tra.

## 4. Rate-limit & virtual key theo team

Mỗi team/service có 1 virtual key riêng (không rate-limit theo end-user cá
nhân — virtual key đại diện cho team/service, phù hợp bài toán multi-tenant
gateway nội bộ). Key tạo qua `seed-keys.sh` gọi `/key/generate`, không hardcode
trong `config.yaml`.

```bash
#!/bin/sh
set -e

check_and_create_key() {
  alias=$1
  rpm=$2
  budget=$3
  team=$4

  existing=$(curl -s -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
    "http://litellm:4000/key/list?key_alias=$alias")

  count=$(echo "$existing" | jq '[.keys[]? // empty | select(.key_alias == "'"$alias"'")] | length' 2>/dev/null || echo 0)

  if [ "$count" -gt 0 ]; then
    echo "Key '$alias' already exists, skip."
    return
  fi

  curl -s -X POST http://litellm:4000/key/generate \
    -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
    -d "{
      \"key_alias\": \"$alias\",
      \"models\": [\"gateway-chat\", \"gateway-chat-openai\", \"gateway-chat-qwen\"],
      \"max_budget\": $budget,
      \"rpm_limit\": $rpm,
      \"metadata\": {\"team\": \"$team\"}
    }"
}

check_and_create_key "team-backend" 20 5 "backend"
check_and_create_key "team-mobile"  20 5 "mobile"
check_and_create_key "ci-bot"       5  1 "ci-bot"
```

- `models` liệt kê cả 3 deployment (`gateway-chat`, `gateway-chat-openai`,
  `gateway-chat-qwen`) — key phải có quyền trên toàn bộ fallback chain, nếu
  không sẽ bị chặn quyền khi Router tự fallback sang deployment ngoài nhóm
  ban đầu.
- `team_id` **không** dùng (LiteLLM team object chưa được tạo qua `/team/new`
  sẽ lỗi nếu tham chiếu) — team chỉ được gắn nhãn qua `metadata.team`.
- Idempotency dựa trên `key_alias` qua `/key/list?key_alias=...`, dùng `jq`
  để parse JSON thay vì grep chuỗi thô (tránh lỗi match do khác biệt
  whitespace trong JSON). Image chạy seed script cần có sẵn `curl` + `jq`.
- Vượt `rpm_limit`/`max_budget` → LiteLLM trả `429` ngay, không tốn call tới
  provider nào (chặn trước khi Router chọn deployment).

**⚠️ Cần xác thực khi implement:** response shape thực tế của
`/key/list?key_alias=...` (field `keys[]` và tên field `key_alias` bên trong)
dựa trên hiểu biết hiện tại về LiteLLM API — cần chạy thử để confirm đúng
cấu trúc JSON trước khi finalize `jq` filter.

## 5. Testing & Error handling

**Test thủ công (chưa cần CI — đó là phase 2):**
1. `docker compose up` → xác nhận thứ tự start đúng healthcheck.
2. Gọi `/v1/chat/completions` với key `team-backend` → response bình thường,
   `model=gateway-chat` (Claude, đường chính).
3. Giả lập Claude fail (sai `api_key` deployment Claude) → gọi lại → response
   vẫn thành công, spend log ghi `model=gateway-chat-openai`.
4. Vượt `rpm_limit` của `ci-bot` → nhận `429`, không tốn call provider.
5. Giả lập cả 3 deployment fail → nhận lỗi cuối (5xx), vẫn có 1 dòng spend
   log với `spend=0`.

**Bảng error handling:**

| Tình huống | HTTP status | Gọi provider? | Spend log? |
|---|---|---|---|
| Virtual key sai/hết hạn | 401 | Không | Không |
| Vượt `rpm_limit`/`max_budget` | 429 | Không | Không |
| Provider timeout/5xx (1 deployment) | ẩn với client — tự fallback | Có, chuyển deployment kế | Có (deployment cuối thành công) |
| Cả 3 deployment đều fail | 500/503 | Có, cả 3 | Có (`spend=0`) |
| Request sai format (4xx) | 400 | Có (deployment đầu), không fallback tiếp | Có |

Format lỗi trả về client: chuẩn OpenAI-compatible
`{"error": {"message", "type", "code"}}`.
