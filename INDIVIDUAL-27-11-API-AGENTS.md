# 27.11 topshirish: API ro'yxati + agentlar taqsimoti

**Shaxsiy topshiriq.** Topshiruvchi: **Muslima** · Telegram: **@Mahamadjonova_muslima**
**Muddat:** 27.11.2026, 21:00 · To'liq fayl + repo: 28.11, 18:00 (`INDIVIDUAL-28-11-AIOS-AaaS.md`)
**Shaxsiy repo:** https://github.com/farrukhovnam/aios_aaas_saas_mars.git

## 1. Tekshirilgan API manbalari

| Manba | Dalil |
|---|---|
| `https://mars-backend-uvh8.onrender.com` (asosiy) | `GET /api/health` → 200, `db:connected`; `GET /api-docs.json` → OpenAPI 3.0.3, v2.1.0, **500 path / 605 operatsiya / 103 tag**, JWT `bearerAuth` |
| `https://mars-backend-six.vercel.app` (eski) | Demo intern login → 200; 6 ta `/api/intern/*` GET → 200. Faqat intern API |
| Hermes lokal | `GET 127.0.0.1:9123/api/health` → 200 `auth_required:true`, `gateway_running:true`; konteyner `running` |
| `mars-lms` MCP | 8 tool: `login`, `branch_me`, `groups`, `students`, `mentors`, `payments`, `finance_overview`, `finance_salaries` |
| `mars_lms` native plugin | 9 read-only tool (`mars_health`, `mars_groups`, …) |
| A2A (Hermes image) | `a2a_discover`, `a2a_call`, `a2a_list`, `a2a_history`, `a2a_orchestrate`, `delegate_task`, `send_message` |

Status legendi: **401** = endpoint bor, auth kerak; **200** = ochiq/mavjud; **404** = yo'q.

**Hermes yo'llari MARS `/api-docs.json` da yo'q** — ular alohida Hermes servisining endpointlari; manba kodi (`hermes-src-full/` ga nisbatan):
`/api/sessions` → `hermes_cli/web_routers/sessions.py:54`; `/api/cron/jobs` → `hermes_cli/web_routers/cron.py:63`; `/api/memory` → `hermes_cli/web_server.py:14396`; `/api/memory/provider` → `:14423`; `/api/memory/providers/{name}/config` → `:7138,7183`; `/api/curator` → `:4284`; `/api/curator/run` → `:4313`; `/api/learning/graph` → `:4323`; `/api/learning/node` → `:4345,4360,4375`; `/api/ops/checkpoints` → `:14818`; `/api/auth/me` → `hermes_cli/dashboard_auth/routes.py:911`; `/api/health`, `/api/status` → `hermes_cli/web_server.py:3649,3740`.
A2A: `plugins/platforms/a2a/plugin.yaml:33-38`, `plugins/platforms/a2a/tools.py:486-596`; `tools/delegate_tool.py:4767-4963`.

## 2. API ro'yxati (agentlar ishlatadigan qismi)

### Identity / RBAC
`POST /role-auth/login`, `POST /role-auth/refresh`, `GET /role-auth/me`, `POST /role-auth/logout`
`POST /ceo/login|/admins/login|/bm/login|/finance/login|/mentors/login|/student-auth/login`
`GET /ceo/me`(401), `/admins/me`, `/mentors/me`, `/finance/me`, `/curator/me`, `/student-auth/me`
`GET /role-panels/{finance-staff,curator,tutor,academic-manager}/overview`, `GET /branch-manager/permissions` (CEO only)

### Filial / BM (ABAC: branch scope)
`GET /bm-dashboard`, `/bm-dashboard/status`, `/bm-dashboard/charts`, `/bm-dashboard/groups`, `/bm-dashboard/payments`
`GET /branch-manager/overview`, `/alerts`, `/activity`, `/employees`, `/notifications`, `/permissions`, `/settings`
`GET /branch-manager/finance/overview`(401), `/payments`, `/revenue`, `/expenses`, `/debts`
`GET /branch-manager/inbox/requests`, `/inbox/expenses`, `/finance/discount-requests`
`GET /branch-manager/requests`, `/issues`, `/reception/tasks`, `/enrollments/pending`
`GET /branch-manager/rooms`, `/rooms/availability`, `/schedule/conflicts`, `/students/{id}/attendance`
Tasdiq: `PATCH /branch-manager/requests/{id}/decision`, `/finance/expenses/{id}/decision`, `/finance/discount-requests/{id}/decision`

### Mentor
`GET /mentor-panel/overview`, `/groups`, `/groups/{id}/progress`, `/schedule`, `/earnings`, `/notifications`
`GET /mentor-panel/homework/submissions`, `/homework-v2/mentor-workbench`, `/quiz-results`, `/requests`
`GET /attendance`(401), `/attendance/stats`, `/attendance/student/{id}`, `/attendance/group/{id}`
`GET /mentors`(401), `/groups`(401), `/groups/stats/overview`

### Moliya / talabalar
`GET /payments`(401), `/payments/stats/overview`, `/payments/stats/monthly-revenue`, `/payments/student/{id}/debt`
`GET /finance/overview`(401), `/finance/payments-by-month`, `/payroll`(401), `/reports-v2/finance`
`GET /students`(401), `/students/stats/overview`, `/dashboard/debtors`, `/dashboard/groups/enrollment`
`GET /leads`(401), `/leads/stats/funnel`, `/curriculum/modules`(200), `/courses/{id}/curriculum`

### State / Memory / Self-improvement (Hermes)
`GET /api/sessions`, `/api/cron/jobs`, `/api/memory`, `/api/curator`, `/api/learning/graph`, `/api/status` — himoyalangan (401)
`GET /api/health`(200), `/api-docs.json`(200)

### Space (`/api/v1/*`)
`/api/v1/auth/login|refresh|me`, `/api/v1/dashboard`, `/api/v1/works`, `/api/v1/battle/*`, `/api/v1/hackathons/*`, `/api/v1/shop/*`, `/api/v1/payments/*`, `/api/v1/notifications`, `/api/v1/edverse`, `/api/v1/algo/tasks`

### Intern (eski backend, ishlaydi)
`POST /api/auth/login`; `GET /api/intern/profile`, `/tasks`, `/attendance`, `/grades`, `/balance`, `/leaderboard` — barchasi 200 (demo hisob bilan)

## 3. Agentlar taqsimoti (har agent = rol + endpoint allowlist)

| Agent | Rol | Endpointlar | Nimani qiladi |
|---|---|---|---|
| Qarzdorlar monitoringi | bm | `/bm/login`; `/branch-manager/finance/debts`, `/finance/payments`, `/dashboard/debtors`, `/payments/student/{id}/debt` | Qarzdorlar ro'yxati va ogohlantirish |
| Davomat nazorati | mentor | `/mentors/login`; `/attendance`, `/attendance/stats`, `/attendance/student/{id}`, `/attendance/group/{id}` | Kam davomatlarni aniqlash |
| Uy vazifasi kuzatuvi | mentor | `/mentors/login`; `/mentor-panel/homework/submissions`, `/homework-v2/mentor-workbench` | Topshirilmagan ishlarni kuzatish |
| Kundalik moliya | bm | `/bm/login`; `/branch-manager/finance/overview`, `/revenue`, `/expenses` | Kunlik daromad/xarajat hisoti (yozish inson bilan) |
| Yangi o'quvchi | bm | `/bm/login`; `/branch-manager/enrollments/pending`, `/leads`, `/leads/stats/funnel` | Enrollment/lead funnel |
| Tasdiqlar | bm | `/bm/login`; `/inbox/requests`, `/inbox/expenses`, `/finance/discount-requests`; `PATCH .../decision` | Tasdiq navbati; yakuniy qaror insonnikida |
| Xona va jadval | bm | `/bm/login`; `/branch-manager/rooms/availability`, `/schedule/conflicts` | Xona/to'qnashuv nazorati |
| Mentor yuklamasi | bm | `/bm/login`; `/mentors`, `/groups`, `/groups/stats/overview`, `/bm-dashboard/attendance/mentors` | Mentorlar yuklamasi |
| Progress auditi | mentor | `/mentors/login`; `/mentor-panel/groups/{id}/progress`, `/courses/{id}/curriculum`, `/curriculum/modules` | Guruh progressi |
| Reception router | bm | `/bm/login`; `/branch-manager/requests`, `/issues`, `/reception/tasks`, `/student-requests` | Ariza/muammolarni yo'naltirish |
| CEO agent | ceo | `/ceo/login`, `/ceo/me`, `/ceo/stats`, `/reports-v2/ceo` | Umumiy hisobot |
| CTO agent | ceo/bm | `/api/health`, `/api-docs.json`, `POST /role-auth/login` | Texnik nazorat (joriy MCP tool'lari tuzatishni talab qiladi) |
| QA / Self-improvement | xizmat | `/api/health`, `/api-docs.json`, `/audit`, Hermes `/api/curator`, `/api/learning/node` | Xatodan o'rganish, smoke |
| A2A Orchestrator | xizmat identity | `a2a_discover/call/list/history/orchestrate`, `delegate_task` | Agentlararo vazifa taqsimoti |

## 4. Ishlatilmaydigan yo'lar (to'qilgan = 0)

- `/api/branch/me`, `/api/branch/groups|students|mentors|payments` → Render'da **404**
- `/api/finance/overview`, `/api/finance/salaries` → Render'da **404** (to'g'risi `/finance/overview`, `/payroll`)
- `/bm/me` → 404 (to'g'risi `/role-auth/me` yoki `/bm-dashboard`)
- `POST /api/health` → yo'q (faqat GET)
- `space` client'dagi prefiksiz `/works`, `/battle/*` → real yo'llar `/api/v1/...`
- `VITE_USE_MOCKS=true` → hech qanday real so'rov yo'q

## 5. Yuborish

27.11 21:00 gacha shu faylni yuboraman; 28.11 18:00 gacha to'liq `INDIVIDUAL-28-11-AIOS-AaaS.md` + shaxsiy repo havolasini yuboraman.
