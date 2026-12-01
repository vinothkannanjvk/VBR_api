# VBR Backend API & Deployment Handoff

Production-ready **NestJS + TypeScript + PostgreSQL + Prisma** backend API built from the VBR Mobile App and Admin Panel UIs.

---

## Repository & Service Locations

- **Workspace Root (Docs, Compose, CI Template)**: `/Users/vinothkannan/Documents/Flutter/VBR_api`
- **Backend Service (`BACKEND_PATH`)**: `/Users/vinothkannan/Documents/Flutter/VBR/lib/modules/admin/backend`
- **Mobile & Admin UI Source (Read-only)**: `/Users/vinothkannan/Documents/Flutter/VBR`

> Deploying developers should inspect `lib/modules/admin/backend/DEPLOYMENT.md` for full Azure PostgreSQL, App Settings, reverse-proxy routing, and seed instructions.

---

## Live & Local URLs

| Purpose | Local Development | Production (Shared Azure Gateway `/testapp`) |
| --- | --- | --- |
| **API Base** | `http://localhost:4000/api/v1` | `https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/api/v1` |
| **Swagger UI** | `http://localhost:4000/api/docs` | `https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/api/docs` |
| **Liveness** | `http://localhost:4000/health` | `https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/health` |
| **DB Readiness** | `http://localhost:4000/health/db` | `https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/health/db` |

---

## Step 1 — UI Discovery: Roles, Entities & Endpoint Blueprint

### Roles & Permissions
| Role | Surface | Access Scope |
| --- | --- | --- |
| `USER` | Mobile App | Auth, Preferences, Published Predictions, VIP Numbers, Monthly Follow, Draw Results & Proofs, Notifications, Public Content |
| `SUPER_ADMIN` | Admin Panel | Full access to Dashboard, Predictions, VIP, Follow Images, Results & Proofs, Notifications, App Content, Settings, Role Toggles, Uploads |
| `CONTENT_ADMIN` | Admin Panel | Manage Predictions, VIP Numbers, Follow Images, Draw Results & Proofs, App Content, Uploads |
| `NOTIFICATION_ADMIN` | Admin Panel | Create, schedule, and manage Push Notifications |
| `VIEWER` | Admin Panel | Read-only Admin Dashboard & listings |

### Entities & Relationships
- **`User`** (`users`) -> `RefreshToken[]`, `UserLoginLog[]`, `Notification[]`, `AdminActivityLog[]`
- **`Prediction`** (`predictions`) — unique `segment` (`mpt`, `daily_draw`, `east_malaysia`, `singapore_pools`, `kerala_dear`) with 3D/4D arrays, `todayFocus`, `extra3D`, India `abcNumbers`/`numbers4D`
- **`VipNumber`** (`vip_numbers`) — unique `(segment, type)` with `todayFocus` and India 4-category fields (`allBoard`, `abc`, `abAcBc`, `d4`)
- **`MonthlyFollowImage`** (`monthly_follow_images`) & **`MonthlyFollowNumber`** (`monthly_follow_numbers`)
- **`DrawResult`** (`draw_results`) & **`WinningProof`** (`winning_proofs`)
- **`Notification`** (`notifications`) — `Sent` / `Scheduled` audience broadcasts
- **`AppContent`** (`app_contents`) — `welcome`, `about_us`, `terms`, `privacy`
- **`AppSettings`** (`app_settings`), **`AdminRoleConfig`** (`admin_role_configs`), **`AdminActivityLog`** (`admin_activity_logs`)

### API Endpoint Map

#### Health & Docs (Excluded from `api/v1`)
- `GET /health` — Liveness probe
- `GET /health/db` — PostgreSQL readiness probe
- `GET /api/docs` — Swagger UI (`/docs` and `/swagger` redirect here)

#### Mobile & Public Endpoints (`/api/v1/...`)
- `POST /auth/login` | `POST /auth/register` | `POST /auth/forgot-password` | `POST /auth/reset-password` | `POST /auth/refresh` | `POST /auth/logout` | `GET /auth/me`
- `GET /app/config` (public) | `PATCH /app/preferences`
- `GET /content` (public) | `GET /content/:contentType` (public)
- `GET /predictions` | `GET /predictions/:segment`
- `GET /vip` | `GET /vip/:segment`
- `GET /monthly-follow`
- `GET /results` | `GET /results/proofs`
- `GET /notifications`

#### Admin Panel Endpoints (`/api/v1/admin/...`)
- `POST /admin/auth/login` | `POST /admin/auth/refresh` | `POST /admin/auth/logout` | `GET /admin/auth/me`
- `GET /admin/dashboard` | `GET /admin/dashboard/users` (search + `All`/`Today`/`Yesterday`/`Last 7 Days`/`Custom` filters + pagination)
- `GET /admin/predictions` | `GET /admin/predictions/:segment` | `POST /admin/predictions` | `PUT /admin/predictions/:segment` | `DELETE /admin/predictions/:segment`
- `GET /admin/vip` | `POST /admin/vip` | `PUT /admin/vip/:id` | `DELETE /admin/vip/:id`
- `GET /admin/monthly-follow` | `POST /admin/monthly-follow/images` | `DELETE /admin/monthly-follow/images/:keyName` | `POST /admin/monthly-follow/numbers` | `DELETE /admin/monthly-follow/numbers/:id`
- `GET /admin/results` | `POST /admin/results` | `PUT /admin/results/:id` | `DELETE /admin/results/:id` | `GET /admin/results/proofs` | `POST /admin/results/proofs` | `DELETE /admin/results/proofs/:id`
- `GET /admin/notifications` | `GET /admin/notifications/:id` | `POST /admin/notifications` | `DELETE /admin/notifications/:id`
- `GET /admin/content` | `GET /admin/content/:contentType` | `POST /admin/content` | `PUT /admin/content/:contentType`
- `GET /admin/settings` | `PUT /admin/settings/profile` | `PUT /admin/settings/password` | `PUT /admin/settings/app` | `PUT /admin/roles/:roleId`
- `POST /admin/uploads` (Azure Blob Storage with local `./uploads` fallback)

---

## Local Run Steps

### Option 1: One-Command Docker Compose
```bash
docker compose up --build
```
In another terminal, run the seed once:
```bash
docker compose exec backend npx prisma db seed
```

### Option 2: Local Node.js + PostgreSQL
```bash
cd /Users/vinothkannan/Documents/Flutter/VBR/lib/modules/admin/backend
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
npm run start:dev
```

---

## Flutter UI Environment Configuration

See [FLUTTER_API_CONFIG.md](file:///Users/vinothkannan/Documents/Flutter/VBR_api/FLUTTER_API_CONFIG.md) for how to configure `API_BASE_URL` in the Flutter Mobile App and Admin Panel using `--dart-define` without hardcoding secrets.

## Deployment Handoff

See [DEPLOYMENT.md](file:///Users/vinothkannan/Documents/Flutter/VBR/lib/modules/admin/backend/DEPLOYMENT.md) for step-by-step Azure deployment instructions and [.github/workflows/deploy-VBR-api.yml](file:///Users/vinothkannan/Documents/Flutter/VBR_api/.github/workflows/deploy-VBR-api.yml) for the CI/CD pipeline template.
