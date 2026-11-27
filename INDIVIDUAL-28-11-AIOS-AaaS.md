# MARS LMS asosida Self-improvement / Digital organization / AIOS / AaaS

**Shaxsiy topshiriq.** Topshiruvchi: **Muslima** · Telegram: **@Mahamadjonova_muslima**
**Tayyorlangan:** 26.11.2026 · **To'liq topshirish:** 28.11, 18:00
**Shaxsiy repo havolasi:** https://github.com/farrukhovnam/aios_aaas_saas_mars.git · **27.11 uchun qisqa variant:** `INDIVIDUAL-27-11-API-AGENTS.md`
**Ma'noda:** `MARS API` = asosiy SaaS backend; `Hermes` = agent gateway + dashboard + A2A/MCP; `AIOS` = ro'larga ajratilgan agent profillari.
**Manba (faqat ma'lumot uchun, topshirilmaydi):** https://github.com/LMS-JAMOL/mirobid-hermes-docker

---

## 0. Xulosa

- Asosiy backend **jonli**: `https://mars-backend-uvh8.onrender.com` → `GET /api/health` = **200** (`success:true, db:connected`). Rasmiy kontrakt `GET /api-docs.json` = **200**, **OpenAPI 3.0.3 / MARS API v2.1.0**, **500 path / 605 operatsiya / 103 tag**, `bearerAuth: JWT`.
- Imkoniyat yetarli: RBAC (rol loginlari + role panellari), ABAC (filial/egalik/tasdiq shartlari), Identity (JWT + `/role-auth/me`), State (sessions/cron/kanban), Memory (Hermes memory + profil xotirasi), A2A (Hermes `a2a_*` va `delegate_task`) — hammasi real kod/endpoint bilan bor.
- **Muammo aniqlangan:** `mars-mcp-server` ning 7 ta GET tool'i `/api/branch/*` va `/api/finance/*` yo'llariga qaragan, ular **asosiy Render backendda 404** (faqat eski Vercel backendda 401/ishlaydi). `mars_lms` pluginidagi `/bm/me` ham **404**. Bu yo'llar tizimda ishlatilmaydi; ularning o'rniga OpenAPI'dagi real yo'llar qo'llanadi (3.2 va 6-bo'lim).

---

## 1. Tekshirish dalillari

| Manba | Tekshiruv | Natija |
|---|---|---|
| Render MARS API | `GET /api/health` | 200, `db:"connected"`, server vaqti 2026-11-26T15:53:07Z |
| Render MARS API | `GET /api-docs.json` | 200, OpenAPI 3.0.3, 500 paths, 605 ops, 103 tag |
| Render MARS API | `GET /groups`, `/students`, `/mentors`, `/payments`, `/finance/overview`, `/payroll`, `/ceo/me`, `/ceo/stats`, `/leads`, `/attendance`, `/homework` (tokensiz) | 401 → endpoint mavjud va himoyalangan |
| Render MARS API | `GET /api/branch/me`, `/api/finance/overview`, `/bm/me` | **404 → yo'q** |
| Vercel (eski KFC) | `POST /api/auth/login` (demo intern) + 6 ta `/api/intern/*` GET | 200/200; faqat intern API, asosiy backend emas |
| Lokal `mars-backend` | kod audit + `scripts/smoke.js` | 44 yetib boruvchi endpoint, 31 Swagger, 20 smoke; server lokal ishlamayapti (`127.0.0.1:7000` ulanmadi) |
| Hermes dashboard | `GET http://127.0.0.1:9123/api/health` | 200: `ok:true, auth_required:true`, `gateway_running:true` |
| Hermes konteyner | `docker inspect --format '{{.State.Status}}' mirobid-hermes` | `running` |
| Hermes himoyalangan API | `/api/sessions`, `/api/memory`, `/api/cron/jobs`, `/api/auth/me` (Basic bilan) | 401 → session token talab qilinadi (kodda mavjud) |
| MCP (`mars-lms`) | `hermes -p cto-muslima mcp test mars-lms` (oldingi audit) | Connected (6656 ms), 8 tool |
| A2A | `hermes-src-full/plugins/platforms/a2a` kodi | 5 tool + JSON-RPC server; lekin ship qilingan configda `a2a_agents` yo'q → ulanish kerak |

---

## 2. MARS API inventari (asosiy kontrakt)

Barcha javoblar: `{ success, message, ...data }`. Auth: `Authorization: Bearer <access>`; access ~15 min, refresh ~30 kun (`/role-auth/refresh`, `/ceo/refresh`, …).

| Guruh (OpenAPI tag) | Operatsiyalar | Asosiy endpointlar (tanlangan) |
|---|---:|---|
| Role Auth / panel | 4 + 4 | `POST /role-auth/login`, `POST /role-auth/refresh`, `GET /role-auth/me`, `POST /role-auth/logout`; `GET /role-panels/{finance-staff,curator,tutor,academic-manager}/overview` |
| CEO Auth + CEO | 6 + 5 | `/ceo/login`, `/ceo/refresh`, `/ceo/me`, `/ceo/stats`, `GET /reports-v2/ceo` |
| Admin / Admin panel | 7 + 9 | `/admins/login`, `/admins/me`, `/admins`, `/admin-panel/branch-health/issues` |
| Mentor Auth + Mentor panel | 5 + 33 | `/mentors/login`, `/mentors/me`, `/mentor-panel/overview`, `/mentor-panel/groups/{id}/progress`, `/mentor-panel/homework/submissions`, `/mentor-panel/earnings` |
| Branch Manager panel + Bm Dashboard | 51 + 7 | `/bm/login`, `/bm-dashboard`, `/branch-manager/overview`, `/branch-manager/permissions`, `/branch-manager/finance/*`, `/branch-manager/inbox/*`, `/branch-manager/rooms/availability` |
| Group / Groups / Student / Students | 6+7+4+5 | `/groups`, `/groups/{id}/approve`, `/groups/stats/overview`, `/students`, `/students/stats/overview` |
| Attendance + Workflow | 16 + 6 | `/attendance`, `/attendance/stats`, `/attendance/student/{id}`, `/attendance/group/{id}`, `/attendance/{id}/finalize` |
| Homework + Homework V2 | 5 + 4 | `/homework`, `/homework/group/{id}`, `/homework-v2/mentor-workbench`, `/homework-v2/review/{id}` |
| Payments + Finance + Payroll | 10+10+3 | `/payments`, `/payments/student/{id}/debt`, `/payments/stats/monthly-revenue`, `/finance/overview`, `/payroll`, `/payroll/{id}/approve` |
| Lead + Enrollment + Curriculum + Courses | 9+5+10+8 | `/leads`, `/leads/stats/funnel`, `/branch-manager/enrollments/pending`, `/curriculum/modules`, `/courses/{id}/curriculum` |
| Progress + Student Balance + Discount + Tariff | 4+4+9+6 | `/progress/student/{id}`, `/student-balance/my`, `/discounts/{id}/approve`, `/tariffs/student/{id}/resolve` |
| Curator + Curator Work + Student Request | 16+8+7 | `/curator/dashboard`, `/curator/groups`, `/curator-work/cases`, `/student-requests/{id}/review` |
| Space (`/api/v1/*`) | 60+ | `/api/v1/auth/login`, `/api/v1/dashboard`, `/api/v1/works`, `/api/v1/battle/*`, `/api/v1/shop/*`, `/api/v1/payments/*`, `/api/v1/edverse`, `/api/v1/algo/tasks` |
| Intern API | ~20 | `/api/auth/login`, `/api/intern/profile`, `/api/intern/tasks`, `/api/intern/attendance/check-in`, `/api/intern/grades`, `/api/intern/balance`, `/api/intern/audit-logs`, `/api/intern/leaderboard` |
| Boshqa | 100+ | `/audit`, `/api/chat`, `/api/rating`, `/api/teams`, `/cash/*`, `/expenses/*`, `/sms/*`, `/surveys/*`, `/certificates/*`, `/meta/entities` |

To'liq ro'yxat: `GET https://mars-backend-uvh8.onrender.com/api-docs.json` (hujjatga kiritilmagan 605 operatsiyaning manbasi).

---

## 3. Integratsiya qatlamlari va ularning haqiqiy holati

### 3.1 Hermes (gateway/dashboard) — mavjud, qisman ishga tushirilgan

| Qatlam | Endpoint/tool | Holat | Manba kodi (`hermes-src-full/` ga nisbatan, `fayl:qator`) |
|---|---|---|---|
| Dashboard | `GET /api/health`, `GET /api/status` | Lokal 200; Basic Auth + session token | `hermes_cli/web_server.py:3649`, `hermes_cli/web_server.py:3740` |
| Identity | `GET /api/auth/me`, `POST /auth/password-login`, `/auth/native/token`, `/auth/native/refresh` | Kodda bor, session talab qiladi (lokal 401 tasdiqlangan) | `hermes_cli/dashboard_auth/routes.py:911`, `:697`, `:974`, `:1027` |
| State | `/api/sessions` (CRUD, messages, fork, chat), `/api/cron/jobs`, `/api/cron/fire`, `/api/ops/checkpoints` | Kodda bor; 401 = himoyalangan | `hermes_cli/web_routers/sessions.py:54,556,602,751`; `hermes_cli/web_routers/cron.py:63,78,136`; `hermes_cli/web_server.py:14818`; `gateway/platforms/api_server.py:2241-2250` |
| Memory | `GET /api/memory`, `PUT /api/memory/provider`, `GET/PUT /api/memory/providers/{name}/config`, `POST .../setup`, memory OAuth | Kodda bor | `hermes_cli/web_server.py:14396,14423,7138,7183,7161`; `hermes_cli/memory_oauth.py:57,73` |
| Self-improvement | `GET /api/curator`, `PUT /api/curator/paused`, `POST /api/curator/run`, `GET /api/learning/graph`, `GET/PUT/DELETE /api/learning/node` | Kodda bor | `hermes_cli/web_server.py:4284,4305,4313,4323,4345,4375,4360` |
| Gateway API server | `/v1/chat/completions`, `/v1/runs`, `/api/jobs`, `/api/sessions` va boshq. | Kodda bor, **ship qilingan configda yoqilmagan** (`API_SERVER_KEY` yo'q) | `gateway/platforms/api_server.py:2214-2278`, `:8384-8389` |
| Webhook | `POST /webhooks/{route}`, `/p/{profile}/webhooks/{route}`, `GET /health` (8644) | Kodda bor, configda yoqilgan | `gateway/platforms/webhook.py:290-299` |

**Eslatma (tekshiruv uchun):** yuqoridagi Hermes yo'llari **MARS OpenAPI ro'yxatida yo'q** — ular alohida Hermes dashboard/gateway servisining endpointlari. Ular "to'qilgan" emasligi yuqoridagi `fayl:qator` manbalar bilan isbotlanadi; MARS backendning `/api-docs.json` ro'yxati faqat MARS resurslarini qamrab oladi.

### 3.2 `mars_lms` native plugin (9 tool, read-only)

| Tool | Upstream | Render holati |
|---|---|---|
| `mars_health` | `GET /api/health` | 200 OK |
| `mars_branch_me` | `GET /bm/me` | **404 — ishlamaydi** |
| `mars_groups`, `mars_students`, `mars_mentors`, `mars_payments` | `GET /groups`, `/students`, `/mentors`, `/payments` | 401 (endpoint bor, auth kerak) |
| `mars_finance_overview` | `GET /finance/overview` | 401 |
| `mars_branch_finance_overview` | `GET /branch-manager/finance/overview` | 401 |
| `mars_finance_salaries` | `GET /payroll` | 401 |

### 3.3 `mars-lms` MCP server (CTO uchun, 8 tool)

| Tool | Upstream | Render | Vercel (eski) |
|---|---|---|---|
| `login` | `POST /api/auth/login` | 401 (demo hisob yo'q) | 200 |
| `branch_me`, `groups`, `students`, `mentors`, `payments` | `/api/branch/me|groups|students|mentors|payments` | **404** | 401 (mavjud) |
| `finance_overview`, `finance_salaries` | `/api/finance/overview`, `/api/finance/salaries` | **404** | 401 (mavjud) |

Xulosa: CTO agenti asosiy backendda shu tool'lar bilan ishlamaydi. `MARS_API_BASE_URL` ni Render qilib qo'yish yetarli emas — server.py dagi yo'llarni 2-bo'limdagi haqiqiy yo'llarga o'zgartirish kerak:

`branch_me → GET /branches` yoki `/bm-dashboard`; `groups → /groups`; `students → /students`; `mentors → /mentors`; `payments → /payments`; `finance_overview → /finance/overview`; `finance_salaries → /payroll`; `login → /role-auth/login` (yoki `/ceo/login`, `/bm/login`).

### 3.4 A2A (agentlararo aloqa)

Hermes image ichida `plugins/platforms/a2a` mavjud:

| Tool | Vazifa |
|---|---|
| `a2a_discover(url)` | `GET {base}/.well-known/agent-card.json` orqali agent imkoniyatlarini olish |
| `a2a_call(agent, message, context_id?)` | JSON-RPC `SendMessage` yuborish |
| `a2a_list()`, `a2a_history(context_id, limit?)` | Agentlar va muloqot tarixi |
| `a2a_orchestrate(capability, message, mode=all|first|best, context_id?)` | Bir necha agentga parallel/sequential tarqatish |
| `delegate_task(...)` | Sub-agent yaratish/boshqarish (`goal`, `context`, `tasks[]`, `role`, `action=spawn|list|steer|stop`) |
| `send_message(target, message, ...)` | Agentlar ichidagi xabarlar (MCP `messages_send` orqali) |

**Tool manbalari:** `plugins/platforms/a2a/plugin.yaml:33-38`, `plugins/platforms/a2a/tools.py:224,396,486-596`; `tools/delegate_tool.py:4767-4963`; `tools/send_message_tool.py:208-245` (`hermes-src-full/` ga nisbatan).

Inbound server: `POST /` (JSON-RPC), `GET /.well-known/agent-card.json`, `GET /health`, `GET /metrics`, shuningdek `POST /p/{profile}/` va `/{slug}/` prefixlari. Autentifikatsiya: `A2A_PEER_TOKENS` / `A2A_BEARER_TOKEN`, token bo'lmasa faqat loopback. Xabar shakli: `{jsonrpc, id, method, params}`; `Message{role, parts[], messageId, contextId}`; `Task{id, contextId, status, artifacts}`.

**Amalga oshirish sharti:** profil `config.yaml` ga `a2a_agents` ro'yxati va peer tokenlarni kiritish; hozir hech bir AIOS profilida bu yo'q.

### 3.5 `space/` frontend

Client 45 ta yo'l chaqiradi, lekin ular `VITE_API_BASE_URL` ga qarab yozilgan (`/works`, `/battle/...`). Asl backend ularni **`/api/v1/` prefiksi** bilan ochadi (`/api/v1/works`, `/api/v1/battle/*`, …). Shuning uchun `baseURL = https://mars-backend-uvh8.onrender.com/api/v1` qilib o'zgartirish yoki servislardagi yo'llarni yangilash kerak. `VITE_USE_MOCKS=true` bo'lsa hech qanday HTTP so'rov yuborilmaydi — tekshiruvda mock hisoblanmaydi.

---

## 4. Talab qilingan tizimlar va ularga mos real API

| Talab | Real asos | Qanday amalga oshiriladi | Manba (MARS = `/api-docs.json`; Hermes = `hermes-src-full/`) |
|---|---|---|---|
| **RBAC** | `/role-auth/login`, rollar: ceo/admin/bm/finance/mentor/curator/student/intern; `/role-panels/*/overview`, `GET /branch-manager/permissions` (CEO only) | Agent har biri o'z roli bilan login qiladi; agent tool'lar ro'larga bog'lanadi; ruxsat berilmagan rol → 403 | MARS: Role Auth / Role Panels / Branch Manager taglari |
| **ABAC** | filial scope (`/branch-manager/*`), egalik (`/homework-submissions/mine`, `/student-balance/my`, `/api/intern/audit-logs`), tasdiq endpointlari (`/branch-manager/requests/{id}/decision`, `/branch-manager/finance/expenses/{id}/decision`, `/discounts/{id}/approve`, `/payroll/{id}/approve`) | `can(subject, action, resource, ctx)`: rol + branch_id + owner_id + amount + state + approval | MARS: Branch Manager / Homework V2 / Student Balance / Discount / Payroll taglari |
| **Identity** | JWT access/refresh (`/role-auth/*`), `/ceo/me`, `/admins/me`, `/mentors/me`, `/finance/me`, `/curator/me`, `/student-auth/me`; Hermes `/api/auth/me`; A2A peer token | Inson = rol + filial + user id; agent = `agent_id`, `profile`, `role`, `scope`, `token` (faqat xotirada) | MARS: Role Auth tagi; Hermes: `hermes_cli/dashboard_auth/routes.py:911` |
| **State** | MARS: `/progress/*`, `/enrollments`, `/attendance`, `/branch-manager/tasks`; Hermes: `/api/sessions`, `/api/cron/jobs`, kanban DB, `/api/ops/checkpoints` | Har qadam `state.json`/session DB ga yoziladi; state o'zgarishi audit log bilan | MARS: Progress/Enrollment/Attendance taglari; Hermes: `hermes_cli/web_routers/sessions.py:54`, `hermes_cli/web_routers/cron.py:63`, `hermes_cli/web_server.py:14818`, `gateway/kanban_watchers.py:211` |
| **Memory** | Hermes `/api/memory`, `memories/`, AIOS profil `config.yaml`: `memory=on`, `user_profile=on`, 1600/900 belgi | Agent xotirasi profil bo'yicha ajratilgan; PII xotiraga kiritilmaydi; eski xotira `curator`/`learning` bilan qayta ko'rib chiqiladi | Hermes: `hermes_cli/web_server.py:14396,14423,7138,7183`; `hermes_cli/memory_oauth.py:57,73`; `agent/memory_manager.py:403`; profil: `seed/profiles/*/config.yaml:7-16` |
| **A2A** | `a2a_*` + `delegate_task` + `send_message`; JSON-RPC/SSE; agent-card discovery | Yuqori darajadagi agent vazifani past darajadagiga `delegate_task` bilan beradi, natija `Task.artifacts` orqali qaytadi | Hermes: `plugins/platforms/a2a/plugin.yaml:33-38`, `plugins/platforms/a2a/tools.py:486-596`, `plugins/platforms/a2a/adapter.py:215-334`; `tools/delegate_tool.py:4767-4963`, `tools/send_message_tool.py:208-245` |
| **Self-improvement** | `/api/curator`, `/api/curator/run`, `/api/learning/graph`, `/api/learning/node` (PUT/DELETE), `/audit`, `/api/intern/audit-logs` | Xatolik -> audit -> learning node -> yangi ko'rsatma -> qayta test (smoke) | Hermes: `hermes_cli/web_server.py:4284,4313,4323,4345,4360,4375`; MARS: `/audit`, `/api/intern/audit-logs` |

**Inson tasdig'i (qizil chiziq):** pul (to'lov, ish haqi, chegirma) va shaxsiy ma'lumotlarni o'zgartirish faqat CFO/CEO yoki ma'lumot egasi tasdig'i bilan. Agent faqat *tavsiya* tayyorlaydi; tasdiq endpointi inson tomonidan chaqiriladi.

---

## 5. Agentlar ro'yxati (API lardan kelib chiqib)

Har bir agent o'z profilining `mcp/aios_server.py` allowlist'i bilan cheklangan. Quyida **faqat tasdiqlangan** endpointlar keltirilgan.

| Agent (Hermes profil) | Rol | Ishlatadigan real endpointlar | Holat |
|---|---|---|---|
| Qarzdorlar monitoringi `mars-aios-qarzdor-monitor` | bm | `POST /bm/login`; `GET /branch-manager/finance/debts`, `/branch-manager/finance/payments`, `/dashboard/debtors`, `/payments/student/{id}/debt` | Endpointlar spec + 401 bilan tasdiqlangan |
| Davomat nazorati `mars-aios-davomat-nazoratchi` | mentor | `POST /mentors/login`; `GET /attendance`, `/attendance/stats`, `/attendance/student/{id}`, `/attendance/group/{id}` | Tasdiqlangan |
| Uy vazifasi `mars-aios-uy-vazifa` | mentor | `POST /mentors/login`; `GET /mentor-panel/homework/submissions`, `/homework-v2/mentor-workbench`, `/homework/group/{id}` | Tasdiqlangan |
| Kundalik moliya `mars-aios-kundalik-moliya` | bm | `POST /bm/login`; `GET /branch-manager/finance/overview`, `/branch-manager/finance/revenue`, `/branch-manager/finance/expenses`; yozish faqat inson tasdig'i bilan `/branch-manager/finance/expenses/{id}/decision` | Tasdiqlangan |
| Yangi o'quvchi `mars-aios-yangi-oquvchi` | bm | `POST /bm/login`; `GET /branch-manager/enrollments/pending`, `/leads`, `/leads/stats/funnel`, `/dashboard/groups/enrollment` | Tasdiqlangan |
| Tasdiqlar `mars-aios-tasdiqlar` | bm | `POST /bm/login`; `GET /branch-manager/inbox/requests`, `/branch-manager/inbox/expenses`, `/branch-manager/finance/discount-requests`; tasdiq: `PATCH /branch-manager/requests/{id}/decision`, `/branch-manager/finance/expenses/{id}/decision` | Tasdiqlangan (yozish inson bilan) |
| Xona va jadval `mars-aios-xona-jadval` | bm | `POST /bm/login`; `GET /branch-manager/rooms`, `/branch-manager/rooms/availability`, `/branch-manager/schedule/conflicts`, `/mentor-panel/schedule` | Tasdiqlangan |
| Mentor yuklamasi `mars-aios-mentor-yuklama` | bm | `POST /bm/login`; `GET /mentors`, `/groups`, `/groups/stats/overview`, `/bm-dashboard/attendance/mentors` | Tasdiqlangan |
| Progress auditor `mars-aios-progress-auditor` | mentor | `POST /mentors/login`; `GET /mentor-panel/groups/{id}/progress`, `/courses/{id}/curriculum`, `/curriculum/modules`, `/progress/group/{groupId}` | Tasdiqlangan (specda bor; noto'g'ri id → 404) |
| Reception router `mars-aios-reception-router` | bm | `POST /bm/login`; `GET /branch-manager/requests`, `/branch-manager/issues`, `/branch-manager/reception/tasks`, `/student-requests` | Tasdiqlangan |
| CEO `mars-aios-ceo` | ceo (qat'iy) | `POST /ceo/login`; `GET /ceo/me`, `/ceo/stats`, `/reports-v2/ceo`, `/dashboard/debtors` | Tasdiqlangan |
| CTO `cto-muslima` + `mars-lms` MCP | ceo/bm/admin | `POST /api/auth/login` (Render'da demo hisob yo'q), `GET /api/health`, `/api-docs.json`; joriy tool'lar `/api/branch/*` va `/api/finance/*` **404** | **Tuzatish kerak** (3.3) |
| QA / Self-improvement | ceo yoki xizmat hisobi | `GET /api/health`, `/api-docs.json`, `/audit`, `/api/intern/audit-logs`; Hermes `/api/curator`, `/api/curator/run`, `/api/learning/graph`, `/api/learning/node`, `/api/sessions` | Tasdiqlangan |
| A2A Orchestrator | xizmat identity | `a2a_discover`, `a2a_call`, `a2a_list`, `a2a_history`, `a2a_orchestrate`, `delegate_task`, `send_message` | Kod bor; `a2a_agents` configga qo'shish kerak |
| CAO | — | `config.yaml` da MCP yo'q; faqat koordinatsiya qoidalari | **MCP ulanmagan** |

---

## 6. A2A xabar namunasi (agent → agent)

```json
{
  "jsonrpc": "2.0",
  "id": "req-20261126-001",
  "method": "SendMessage",
  "params": {
    "message": {
      "role": "user",
      "messageId": "msg-001",
      "contextId": "ctx-debt-2026-11",
      "parts": [
        { "kind": "text", "text": "2-filial qarzdorlarini tekshir va hisobot tayyorla" },
        { "kind": "data", "data": { "branch_id": "…", "threshold_days": 7 } }
      ]
    }
  }
}
```

ABAC qarori namunasi:

```text
can(agent="mars-aios-tasdiqlar", action="decide", resource="expense", ctx={
  role: "bm",
  branch_id: agent.branch_id,          # resource.branch_id bilan teng bo'lishi shart
  owner_id: resource.created_by,
  amount: resource.amount,
  state: "pending",
  approval: null                       # > 1 000 000 UZS bo'lsa CFO/CEO tasdig'i shart
})
```

---

## 7. Ishlatishga **ruxsat etilmagan** (to'qilgan) yo'llar — 0

| Yo'l | Sabab |
|---|---|
| `/api/branch/me`, `/api/branch/groups`, `/api/branch/students`, `/api/branch/mentors`, `/api/branch/payments` | Render backendda **404**; faqat eski Vercel'da mavjud |
| `/api/finance/overview`, `/api/finance/salaries` | Render backendda **404**; to'g'risi `/finance/overview`, `/payroll` |
| `/bm/me` | Render va Vercel'da **404**; to'g'risi `/role-auth/me` yoki `/bm-dashboard` |
| `/parents/login` (Render), `/branch`, `/mentor` (lokal) | Render'da 404; lokal source'da router mount qilinmagan |
| `POST /api/health` | Faqat hujjatda xato; kodda **GET** |
| `space` dagi `/works`, `/battle/*`, `/shop/*` (prefiksiz) | Faqat client taklifi; real yo'llar `/api/v1/...` |
| `VITE_USE_MOCKS=true` natijalari | Hech qanday tarmoq so'rovi yuborilmaydi |

---

## 8. Qayta tekshirish buyruqlari

```bash
curl -s https://mars-backend-uvh8.onrender.com/api/health
curl -s https://mars-backend-uvh8.onrender.com/api-docs.json | python -c \
  "import json,sys; d=json.load(sys.stdin); print(d['openapi'], len(d['paths']), d['info']['version'])"

# Endpoint bor-yo'qligi: 401 = bor+himoyalangan, 404 = yo'q
for p in /groups /students /mentors /payments /finance/overview /payroll /ceo/me \
         /bm/me /api/branch/me /api/finance/overview; do
  printf "%s " "$p"; curl -s -o /dev/null -w "%{http_code}\n" \
    "https://mars-backend-uvh8.onrender.com$p"
done

# Hermes (lokal, Basic Auth talab qilinadi)
curl -u "$HERMES_DASHBOARD_BASIC_AUTH_USERNAME:$HERMES_DASHBOARD_BASIC_AUTH_PASSWORD" \
  http://127.0.0.1:9123/api/health
docker inspect --format '{{.State.Status}}' mirobid-hermes
```

---

## 9. Keyingi qadamlar (muddat ichida)

1. `mars-mcp-server/server.py` dagi 7 ta yo'lni 3.3 jadvalidagi real yo'llarga almashtirish; `login` ni `/role-auth/login` ga o'tkazish.
2. `mars_lms` pluginida `/bm/me` → `/role-auth/me`, `mars_finance_salaries` da `limit=20` hardcode olib tashlash.
3. Har bir AIOS profilining `config.yaml` ga `a2a_agents` va peer token qo'shish; `delegate_task` orqali CEO → BM → mentor zanjirini sinash.
4. `space` servislarining base URL'ini `.../api/v1` ga o'zgartirib, mock'siz smoke o'tkazish.
5. QA: 3.2/3.3 jadvalidagi barcha endpointlar uchun 401/200 kutish; 404 chiqsa endpoint tizimga kiritilmaydi.
