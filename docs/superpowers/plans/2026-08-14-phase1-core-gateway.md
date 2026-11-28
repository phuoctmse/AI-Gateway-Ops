# Phase 1 Core Gateway Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up a working LiteLLM gateway (behind Nginx, backed by Redis + Postgres) that routes chat completions to Claude, falls back to OpenAI then Alibaba Qwen on failure, rate-limits per team via virtual keys, and logs every request to Postgres — all via Docker Compose.

**Architecture:** Nginx (TLS termination, only host-exposed port) → LiteLLM proxy (Router with 3 separate `model_name` deployments joined by an explicit `fallbacks` chain, no custom middleware) → Redis (rate-limit/budget counters) + Postgres (built-in spend logs via LiteLLM's own Prisma schema). A one-shot `seed-keys` service provisions per-team virtual keys via LiteLLM's HTTP API after `litellm` reports healthy.

**Tech Stack:** Docker Compose, `ghcr.io/berriai/litellm` (proxy image), `postgres:16-alpine`, `redis:7-alpine`, `nginx:1.27-alpine`, Alpine + `curl`/`jq` for the seed-keys image, shell scripts for verification (no app code, no test framework — this is infra/config work).

## Global Constraints

- Redis, Postgres, and LiteLLM must NOT publish ports to the host — only `nginx` publishes `443:443`. (spec §1)
- Startup order via `depends_on` + `condition: service_healthy`: postgres/redis → litellm → seed-keys and nginx. (spec §1)
- `seed-keys` runs once and exits (`restart: "no"`), triggered by `litellm: service_healthy`, not gated on nginx or vice versa. (spec §1)
- Router config uses 3 separate `model_name` values (`gateway-chat`, `gateway-chat-openai`, `gateway-chat-qwen`) joined via `router_settings.fallbacks` — never one shared `model_name` across deployments (causes load-balancing instead of ordered fallback). (spec §2)
- Per-deployment: `request_timeout: 30` for Claude/OpenAI, `request_timeout: 45` for Qwen, `num_retries: 0` on all three. (spec §3)
- `router_settings.allowed_fails: 1` and `cooldown_time: 60`. (spec §3)
- Virtual keys: no `team_id` (LiteLLM team object is out of scope for phase 1) — team is tagged only via `metadata.team`. Each key's `models` list must include all 3 deployment names, not just `gateway-chat`. (spec §4)
- Seed script idempotency check must use `key_alias` + `jq` against `/key/list`, never plain `grep` on raw JSON. (spec §4)
- No custom logging callback, no custom Postgres schema — logging relies entirely on LiteLLM's built-in spend-log feature (`database_url`). (spec §2, "Ngoài phạm vi")

---

## File Structure

```
.env.example                     # all secrets/config, gitignored .env holds real values
.gitignore
docker-compose.yml                # built up incrementally across Task 1-4
litellm/
  config.yaml                     # Router: model_list + fallbacks + redis/db wiring
nginx/
  nginx.conf                      # TLS termination + reverse proxy to litellm
  certs/                          # generated, gitignored
seed-keys/
  Dockerfile                      # alpine + curl + jq
  seed-keys.sh                    # idempotent /key/generate per team
scripts/
  generate-dev-cert.sh            # self-signed cert for nginx
  test-task1-datastores.sh
  test-task2-litellm.sh
  test-task3-seed-keys.sh
  test-task4-nginx.sh
  test-task5-e2e.sh
```

---

### Task 1: Project scaffolding + Postgres/Redis datastores

**Files:**
- Create: `.env.example`
- Create: `.gitignore`
- Create: `docker-compose.yml`
- Create: `scripts/test-task1-datastores.sh`

**Interfaces:**
- Produces: `docker-compose.yml` with `postgres` and `redis` services on the default compose network, reachable by other services as hostnames `postgres` (port 5432) and `redis` (port 6379). Env vars `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` defined in `.env`.

- [ ] **Step 1: Write `.env.example`**

```
POSTGRES_USER=litellm
POSTGRES_PASSWORD=changeme
POSTGRES_DB=litellm
LITELLM_MASTER_KEY=sk-master-changeme
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
DASHSCOPE_API_KEY=
```

- [ ] **Step 2: Write `.gitignore`**

```
.env
nginx/certs/
```

- [ ] **Step 3: Copy `.env.example` to `.env` for local use**

Run: `cp .env.example .env`
Then edit `.env` and fill in real values for `POSTGRES_PASSWORD` and `LITELLM_MASTER_KEY` (provider API keys can stay empty until Task 5).

- [ ] **Step 4: Write the verification script (fails before compose file exists)**

`scripts/test-task1-datastores.sh`:
```sh
#!/bin/sh
set -e
docker compose up -d postgres redis

for svc in postgres redis; do
  echo "Waiting for $svc to be healthy..."
  ok=0
  for i in $(seq 1 30); do
    cid=$(docker compose ps -q "$svc")
    if [ -n "$cid" ]; then
      status=$(docker inspect --format='{{.State.Health.Status}}' "$cid")
      if [ "$status" = "healthy" ]; then
        echo "$svc is healthy"
        ok=1
        break
      fi
    fi
    sleep 2
  done
  if [ "$ok" -ne 1 ]; then
    echo "FAIL: $svc did not become healthy"
    docker compose logs "$svc" --tail 50
    exit 1
  fi
done
echo "PASS: postgres and redis healthy"
```

Run: `chmod +x scripts/test-task1-datastores.sh`

- [ ] **Step 5: Run the script to confirm it fails**

Run: `./scripts/test-task1-datastores.sh`
Expected: FAIL — `docker compose up` errors because `docker-compose.yml` doesn't exist yet (`no configuration file provided`).

- [ ] **Step 6: Write `docker-compose.yml` with postgres + redis**

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:
```

- [ ] **Step 7: Run the script again to confirm it passes**

Run: `./scripts/test-task1-datastores.sh`
Expected: `PASS: postgres and redis healthy`

- [ ] **Step 8: Commit**

```bash
git add .env.example .gitignore docker-compose.yml scripts/test-task1-datastores.sh
git commit -m "Add postgres and redis datastores with healthchecks"
```

---

### Task 2: LiteLLM proxy with Router fallback chain

**Files:**
- Create: `litellm/config.yaml`
- Modify: `docker-compose.yml` (append `litellm` service)
- Create: `scripts/test-task2-litellm.sh`

**Interfaces:**
- Consumes: `postgres` (host `postgres:5432`), `redis` (host `redis:6379`) from Task 1.
- Produces: `litellm` service reachable internally at `litellm:4000`, exposing `/v1/chat/completions`, `/v1/models`, `/health/liveliness`, `/key/generate`, `/key/list`. Public model names: `gateway-chat`, `gateway-chat-openai`, `gateway-chat-qwen`.

- [ ] **Step 1: Write `litellm/config.yaml`**

```yaml
model_list:
  - model_name: gateway-chat
    litellm_params:
      model: anthropic/claude-3-5-sonnet-20241022
      api_key: os.environ/ANTHROPIC_API_KEY
      request_timeout: 30
      num_retries: 0
  - model_name: gateway-chat-openai
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY
      request_timeout: 30
      num_retries: 0
  - model_name: gateway-chat-qwen
    litellm_params:
      model: dashscope/qwen-max
      api_key: os.environ/DASHSCOPE_API_KEY
      request_timeout: 45
      num_retries: 0

router_settings:
  fallbacks:
    - gateway-chat: [gateway-chat-openai, gateway-chat-qwen]
  allowed_fails: 1
  cooldown_time: 60

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
  redis_host: redis
  redis_port: "6379"

litellm_settings:
  drop_params: true
```

- [ ] **Step 2: Write the verification script (fails before service exists)**

`scripts/test-task2-litellm.sh`:
```sh
#!/bin/sh
set -e
docker compose up -d postgres redis litellm

echo "Waiting for litellm to be healthy..."
ok=0
for i in $(seq 1 30); do
  cid=$(docker compose ps -q litellm)
  if [ -n "$cid" ]; then
    status=$(docker inspect --format='{{.State.Health.Status}}' "$cid")
    if [ "$status" = "healthy" ]; then
      ok=1
      break
    fi
  fi
  sleep 2
done
if [ "$ok" -ne 1 ]; then
  echo "FAIL: litellm did not become healthy"
  docker compose logs litellm --tail 80
  exit 1
fi
echo "litellm is healthy"

echo "Checking registered model list..."
docker compose exec -T litellm python -c "
import urllib.request, json, os
req = urllib.request.Request(
    'http://localhost:4000/v1/models',
    headers={'Authorization': 'Bearer ' + os.environ['LITELLM_MASTER_KEY']}
)
data = json.loads(urllib.request.urlopen(req).read())
ids = sorted(m['id'] for m in data['data'])
expected = sorted(['gateway-chat', 'gateway-chat-openai', 'gateway-chat-qwen'])
assert ids == expected, f'Unexpected models: {ids}'
print('PASS: model list matches', ids)
"
```

Run: `chmod +x scripts/test-task2-litellm.sh`

- [ ] **Step 3: Run the script to confirm it fails**

Run: `./scripts/test-task2-litellm.sh`
Expected: FAIL — `docker compose up -d postgres redis litellm` errors with `service "litellm" is not defined` (or a pull error if the image name is wrong before the service block exists).

- [ ] **Step 4: Append the `litellm` service to `docker-compose.yml`**

Add under `services:` (alongside `postgres`/`redis` from Task 1):

```yaml
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY}
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      DASHSCOPE_API_KEY: ${DASHSCOPE_API_KEY}
    volumes:
      - ./litellm/config.yaml:/app/config.yaml:ro
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:4000/health/liveliness')"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s
```

Note: use `/health/liveliness` (lightweight liveness probe), not the generic `/health` endpoint — `/health` actively pings every configured provider, which costs money and would fail before real API keys are filled in.

- [ ] **Step 5: Run the script again to confirm it passes**

Run: `./scripts/test-task2-litellm.sh`
Expected: `litellm is healthy` then `PASS: model list matches ['gateway-chat', 'gateway-chat-openai', 'gateway-chat-qwen']`

If it fails at the healthcheck step, run `docker compose logs litellm` — most likely cause is `DATABASE_URL`/Prisma migration taking longer than `start_period`; rerun the script once more before treating it as a real failure.

- [ ] **Step 6: Commit**

```bash
git add litellm/config.yaml docker-compose.yml scripts/test-task2-litellm.sh
git commit -m "Add litellm proxy with 3-deployment fallback chain"
```

---

### Task 3: Per-team virtual key provisioning (`seed-keys`)

**Files:**
- Create: `seed-keys/Dockerfile`
- Create: `seed-keys/seed-keys.sh`
- Modify: `docker-compose.yml` (append `seed-keys` service)
- Create: `scripts/test-task3-seed-keys.sh`

**Interfaces:**
- Consumes: `litellm:4000` HTTP API (`/key/generate`, `/key/list`) from Task 2, `LITELLM_MASTER_KEY` env var.
- Produces: 3 virtual keys with `key_alias` values `team-backend`, `team-mobile`, `ci-bot`, each granted all 3 model names, each printed to stdout (visible via `docker compose logs seed-keys`) for use in Task 5.

- [ ] **Step 1: Write `seed-keys/seed-keys.sh`**

```sh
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

  response=$(curl -s -X POST http://litellm:4000/key/generate \
    -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
    -d "{
      \"key_alias\": \"$alias\",
      \"models\": [\"gateway-chat\", \"gateway-chat-openai\", \"gateway-chat-qwen\"],
      \"max_budget\": $budget,
      \"rpm_limit\": $rpm,
      \"metadata\": {\"team\": \"$team\"}
    }")

  key=$(echo "$response" | jq -r '.key')
  echo "Created key for '$alias': $key"
}

check_and_create_key "team-backend" 20 5 "backend"
check_and_create_key "team-mobile"  20 5 "mobile"
check_and_create_key "ci-bot"       5  1 "ci-bot"
```

Run: `chmod +x seed-keys/seed-keys.sh`

- [ ] **Step 2: Write `seed-keys/Dockerfile`**

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl jq
COPY seed-keys.sh /seed-keys.sh
RUN chmod +x /seed-keys.sh
ENTRYPOINT ["/seed-keys.sh"]
```

- [ ] **Step 3: Write the verification script (fails before service exists)**

`scripts/test-task3-seed-keys.sh`:
```sh
#!/bin/sh
set -e
docker compose up -d postgres redis litellm
docker compose up --build seed-keys
exit_code=$(docker inspect --format='{{.State.ExitCode}}' "$(docker compose ps -a -q seed-keys)")
if [ "$exit_code" != "0" ]; then
  echo "FAIL: seed-keys exited with $exit_code"
  docker compose logs seed-keys
  exit 1
fi

echo "Verifying 3 keys exist..."
docker compose exec -T litellm python -c "
import urllib.request, json, os
req = urllib.request.Request(
    'http://localhost:4000/key/list',
    headers={'Authorization': 'Bearer ' + os.environ['LITELLM_MASTER_KEY']}
)
data = json.loads(urllib.request.urlopen(req).read())
aliases = sorted(k['key_alias'] for k in data['keys'])
expected = sorted(['team-backend', 'team-mobile', 'ci-bot'])
assert aliases == expected, f'Unexpected aliases: {aliases}'
print('PASS: keys present', aliases)
"

echo "Verifying idempotency (second run skips all 3)..."
rerun_log=$(docker compose up seed-keys 2>&1)
count=$(echo "$rerun_log" | grep -c "already exists" || true)
if [ "$count" != "3" ]; then
  echo "FAIL: expected 3 'already exists' lines, got $count"
  echo "$rerun_log"
  exit 1
fi
echo "PASS: seed-keys is idempotent"
```

Run: `chmod +x scripts/test-task3-seed-keys.sh`

- [ ] **Step 4: Run the script to confirm it fails**

Run: `./scripts/test-task3-seed-keys.sh`
Expected: FAIL — `docker compose up --build seed-keys` errors with `service "seed-keys" is not defined`.

- [ ] **Step 5: Append the `seed-keys` service to `docker-compose.yml`**

```yaml
  seed-keys:
    build: ./seed-keys
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY}
    depends_on:
      litellm:
        condition: service_healthy
    restart: "no"
```

- [ ] **Step 6: Inspect the real `/key/list` response shape before trusting the jq filter**

The `jq` filter in `seed-keys.sh` and in the verification script assumes the response looks like `{"keys": [{"key_alias": "...", ...}, ...]}`. This is an assumption carried over from the design doc, not yet confirmed against a live server.

Run:
```bash
docker compose up -d postgres redis litellm
docker compose exec -T litellm python -c "
import urllib.request, os
req = urllib.request.Request('http://localhost:4000/key/list', headers={'Authorization': 'Bearer ' + os.environ['LITELLM_MASTER_KEY']})
print(urllib.request.urlopen(req).read().decode())
"
```
Compare the printed JSON structure against the `.keys[]?` / `.key_alias` paths used in `seed-keys/seed-keys.sh` (Step 1) and `scripts/test-task3-seed-keys.sh` (Step 3). If the real shape differs (e.g. a top-level array instead of `{"keys": [...]}`, or a differently-named field), edit both scripts' `jq` filters to match before continuing.

- [ ] **Step 7: Run the script again to confirm it passes**

Run: `./scripts/test-task3-seed-keys.sh`
Expected: `PASS: keys present ['ci-bot', 'team-backend', 'team-mobile']` then `PASS: seed-keys is idempotent`

- [ ] **Step 8: Commit**

```bash
git add seed-keys/ docker-compose.yml scripts/test-task3-seed-keys.sh
git commit -m "Add idempotent per-team virtual key seeding"
```

---

### Task 4: Nginx TLS termination + reverse proxy

**Files:**
- Create: `nginx/nginx.conf`
- Create: `scripts/generate-dev-cert.sh`
- Modify: `docker-compose.yml` (append `nginx` service)
- Create: `scripts/test-task4-nginx.sh`

**Interfaces:**
- Consumes: `litellm:4000` from Task 2.
- Produces: `https://localhost/*` on the host, proxying to `litellm:4000`. Only service publishing a host port (`443:443`).

- [ ] **Step 1: Write `nginx/nginx.conf`**

```nginx
events {}

http {
    upstream litellm_upstream {
        server litellm:4000;
    }

    server {
        listen 443 ssl;
        server_name localhost;

        ssl_certificate     /etc/nginx/certs/dev-cert.pem;
        ssl_certificate_key /etc/nginx/certs/dev-key.pem;

        location / {
            proxy_pass http://litellm_upstream;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_read_timeout 90s;
        }
    }
}
```

- [ ] **Step 2: Write `scripts/generate-dev-cert.sh`**

```sh
#!/bin/sh
set -e
mkdir -p nginx/certs
openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout nginx/certs/dev-key.pem \
  -out nginx/certs/dev-cert.pem \
  -days 365 \
  -subj "/CN=localhost"
echo "Generated self-signed cert at nginx/certs/"
```

Run: `chmod +x scripts/generate-dev-cert.sh`

- [ ] **Step 3: Write the verification script (fails before service exists)**

`scripts/test-task4-nginx.sh`:
```sh
#!/bin/sh
set -e
./scripts/generate-dev-cert.sh
docker compose up -d postgres redis litellm nginx

echo "Waiting for nginx to proxy to litellm..."
code="000"
for i in $(seq 1 15); do
  code=$(curl -sk -o /dev/null -w "%{http_code}" https://localhost/health/liveliness || echo "000")
  if [ "$code" = "200" ]; then
    echo "PASS: nginx proxies to litellm, got 200"
    exit 0
  fi
  sleep 2
done
echo "FAIL: expected 200 from https://localhost/health/liveliness, got $code"
docker compose logs nginx --tail 50
exit 1
```

Run: `chmod +x scripts/test-task4-nginx.sh`

- [ ] **Step 4: Run the script to confirm it fails**

Run: `./scripts/test-task4-nginx.sh`
Expected: FAIL — `docker compose up -d postgres redis litellm nginx` errors with `service "nginx" is not defined`.

- [ ] **Step 5: Append the `nginx` service to `docker-compose.yml`**

```yaml
  nginx:
    image: nginx:1.27-alpine
    ports:
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      litellm:
        condition: service_healthy
```

- [ ] **Step 6: Run the script again to confirm it passes**

Run: `./scripts/test-task4-nginx.sh`
Expected: `PASS: nginx proxies to litellm, got 200`

- [ ] **Step 7: Commit**

```bash
git add nginx/nginx.conf scripts/generate-dev-cert.sh docker-compose.yml scripts/test-task4-nginx.sh
git commit -m "Add nginx TLS termination and reverse proxy"
```

---

### Task 5: End-to-end verification (fallback, rate-limit, full-chain-failure)

**Files:**
- Create: `scripts/test-task5-e2e.sh`

**Interfaces:**
- Consumes: everything from Tasks 1-4, plus real `ANTHROPIC_API_KEY`/`OPENAI_API_KEY`/`DASHSCOPE_API_KEY` values in `.env` (this task cannot pass with empty provider keys — fill them in before running).

This task requires live provider credentials, so unlike Tasks 1-4 it cannot be driven by a single pass/fail script run blind — you run it once to confirm the happy path, then deliberately break one deployment's key to prove fallback, then restore it. Each step below is a self-contained, independently-runnable check.

- [ ] **Step 1: Manual check — invalid virtual key returns 401**

This is access control per-team, the core reason virtual keys exist — it's checked explicitly here rather than assumed, unlike generic 400s which are standard LiteLLM validation behavior not specific to this project. Doesn't need real provider keys, only `litellm` + `nginx` up (Tasks 1-4 complete).

Run:
```bash
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost/v1/chat/completions \
  -H "Authorization: Bearer sk-this-key-does-not-exist" \
  -H "Content-Type: application/json" \
  -d '{"model": "gateway-chat", "messages": [{"role": "user", "content": "hi"}]}'
```
Expected: `401`

If it returns anything else (e.g. `500`), check `docker compose logs litellm` — a `500` there usually means `LITELLM_MASTER_KEY`/`general_settings.master_key` isn't wired up correctly rather than the request being rejected as unauthorized, and needs fixing before continuing to Step 2.

- [ ] **Step 2: Fill in real provider API keys**

Edit `.env` and set real values for `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `DASHSCOPE_API_KEY`. Then:

Run: `docker compose up -d --force-recreate litellm`
(recreates the container so it picks up the new env values)

- [ ] **Step 3: Write `scripts/test-task5-e2e.sh` — happy path + rate-limit + full-chain-failure**

```sh
#!/bin/sh
set -e

BACKEND_KEY=$(docker compose logs seed-keys | grep "team-backend" | sed -n "s/.*: \(sk-[^ ]*\).*/\1/p" | tail -1)
CI_KEY=$(docker compose logs seed-keys | grep "ci-bot" | sed -n "s/.*: \(sk-[^ ]*\).*/\1/p" | tail -1)

if [ -z "$BACKEND_KEY" ] || [ -z "$CI_KEY" ]; then
  echo "FAIL: could not extract keys from seed-keys logs. Run 'docker compose logs seed-keys' and check the output format."
  exit 1
fi

echo "== Happy path: gateway-chat via team-backend key =="
resp=$(curl -sk https://localhost/v1/chat/completions \
  -H "Authorization: Bearer $BACKEND_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gateway-chat", "messages": [{"role": "user", "content": "say OK"}]}')
echo "$resp" | jq -e '.choices[0].message.content' >/dev/null
model_used=$(echo "$resp" | jq -r '.model')
echo "PASS: got a response, model=$model_used"

echo "== Rate-limit: ci-bot key, rpm_limit=5 =="
count_429=0
for i in $(seq 1 8); do
  code=$(curl -sk -o /dev/null -w "%{http_code}" https://localhost/v1/chat/completions \
    -H "Authorization: Bearer $CI_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model": "gateway-chat", "messages": [{"role": "user", "content": "hi"}]}')
  if [ "$code" = "429" ]; then
    count_429=$((count_429 + 1))
  fi
done
if [ "$count_429" -gt 0 ]; then
  echo "PASS: got $count_429 x 429 after exceeding rpm_limit"
else
  echo "FAIL: expected at least one 429 within 8 rapid requests"
  exit 1
fi

echo "All automated e2e checks passed."
```

Run: `chmod +x scripts/test-task5-e2e.sh`

- [ ] **Step 4: Run the happy-path + rate-limit checks**

Run: `./scripts/test-task5-e2e.sh`
Expected: `PASS: got a response, model=...` (should read `gateway-chat` on the happy path since Claude is healthy) then `PASS: got N x 429 after exceeding rpm_limit`

- [ ] **Step 5: Manually verify fallback by breaking the primary deployment**

Edit `.env`, set `ANTHROPIC_API_KEY=sk-invalid-for-testing`, then:
```bash
docker compose up -d --force-recreate litellm
curl -sk https://localhost/v1/chat/completions \
  -H "Authorization: Bearer $BACKEND_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gateway-chat", "messages": [{"role": "user", "content": "say OK"}]}' | jq -r '.model'
```
Expected output: `gateway-chat-openai` (Router failed over to the second deployment in the chain).

Then confirm the spend log recorded the fallback deployment, not the failed one:
```bash
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'SELECT model FROM "LiteLLM_SpendLogs" ORDER BY "startTime" DESC LIMIT 1;'
```
Expected: `gateway-chat-openai`.

Note: this assumes LiteLLM's Prisma table is named `LiteLLM_SpendLogs` with a `model` and `startTime` column, per the design doc. If the query errors with "relation does not exist" or "column does not exist", first run `docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c '\dt'` to list actual table names, then `\d "<actual_table_name>"` to list columns, and adjust the query above accordingly.

Restore `.env` to the real `ANTHROPIC_API_KEY` afterward and run `docker compose up -d --force-recreate litellm` again.

- [ ] **Step 6: Manually verify full-chain failure**

Edit `.env`, set all three of `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `DASHSCOPE_API_KEY` to invalid values, then:
```bash
docker compose up -d --force-recreate litellm
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost/v1/chat/completions \
  -H "Authorization: Bearer $BACKEND_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gateway-chat", "messages": [{"role": "user", "content": "say OK"}]}'
```
Expected: `500` or `503` (all three deployments failed).

```bash
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'SELECT model, spend FROM "LiteLLM_SpendLogs" ORDER BY "startTime" DESC LIMIT 1;'
```
Expected: a row exists with `spend = 0`.

Restore `.env` to all 3 real keys afterward and run `docker compose up -d --force-recreate litellm` again.

- [ ] **Step 7: Commit**

```bash
git add scripts/test-task5-e2e.sh
git commit -m "Add end-to-end fallback, rate-limit, and failure verification"
```

---

## Self-Review Notes

- **Spec coverage:** §1 architecture/compose → Tasks 1-4. §2 request/response schema + Router model aliasing → Task 2. §3 timeout/fallback/cooldown → Task 2 config + Task 5 Step 5. §4 rate-limit/virtual keys → Task 3 + Task 5 Steps 4-5. §5 testing/error table → Task 5 (401 invalid key — Step 1, happy path + rate-limit 429 — Step 4, provider-fail fallback — Step 5, full-chain 5xx — Step 6; 400 bad-request case is standard LiteLLM request validation, not project-specific config, so it's not worth a dedicated script — unlike 401, which is core per-team access control this project configures via virtual keys).
- **Assumptions flagged for verification against the live server rather than asserted as fact:** `/key/list` response shape (Task 3 Step 6) and `LiteLLM_SpendLogs` table/column names (Task 5 Step 4) — both carried over from the design doc's own flagged uncertainty.
- **Type/name consistency check:** `gateway-chat` / `gateway-chat-openai` / `gateway-chat-qwen` used identically across `litellm/config.yaml`, `seed-keys.sh`, and all test scripts. `key_alias` values (`team-backend`, `team-mobile`, `ci-bot`) consistent across Task 3 and Task 5. Service hostnames (`postgres`, `redis`, `litellm`, `nginx`) consistent across all compose service definitions.
