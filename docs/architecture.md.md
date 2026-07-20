# School Management System — Architecture Document
**Multi-School SaaS Platform**
Stack: Flutter · Node.js/Express · PostgreSQL · Prisma · JWT · Render

---

## 1. High-Level Architecture

```
Flutter Client  --HTTPS/REST-->  Node/Express API  --Prisma-->  PostgreSQL
(Admin/Teacher/                  (Render Web Svc)               (Render DB)
Student/Parent) <--JSON--------
```

- **Single Flutter codebase**, role-aware UI (one app, different dashboards rendered based on JWT role — not four separate apps).
- **Single Express API**, horizontally scalable, stateless (all state in DB/JWT, no server-side sessions).
- **Single PostgreSQL database, shared schema, tenant-scoped by `schoolId`.** This is the standard, proven approach for SaaS at this scale — much simpler to operate on Render than schema-per-tenant or database-per-tenant, and Postgres handles millions of rows fine with proper indexing. Revisit only if a single school ever needs dedicated infrastructure for compliance reasons.

---

## 2. Multi-Tenancy Strategy

**Model: Shared database, shared schema, discriminator column.**

- Every tenant-owned table carries a `schoolId` foreign key.
- **The `schoolId` is never trusted from the client** — it's derived server-side from the authenticated user's JWT on every request. This is the single most important security rule in the whole system (detailed in Section 6).
- A Prisma middleware (or a thin repository layer) automatically injects `WHERE schoolId = currentSchoolId` into every tenant-scoped query, so individual route handlers can't forget it.
- **Global, non-tenant tables** sit outside this scoping: `School`, `Subscription/Plan`, `PlatformAdmin`, `PlatformAuditLog`.

**Identity model (v1 decision):** each user account belongs to exactly one school (`User.schoolId`), except Platform/Super Admins, whose `schoolId` is null. A parent with children at two different schools is an edge case — documented as a future extension (a `UserSchoolMembership` join table) rather than solved now, to keep v1 clean. Flag this to me when we reach the Users module if you want it built in from day one instead.

---

## 3. User Roles & Permission Model

| Role | Scope | Belongs to a school? |
|---|---|---|
| Super Admin (Platform Owner) | Entire platform — onboards schools, manages billing/subscriptions, impersonates for support | No |
| School Admin | Full control within their one school | Yes |
| Teacher | Their assigned classes/subjects only | Yes |
| Student | Their own records only | Yes |
| Parent/Guardian | Their linked children's records only | Yes |
| (optional, later) Accountant, Librarian, Non-teaching Staff | Scoped subsets within their school | Yes |

**Authorization approach: RBAC + row-level ownership**, two layers:
1. **Role check** — does this role have permission to call this endpoint at all? (middleware, coarse-grained)
2. **Ownership/scope check** — even if the role is allowed, is this specific record theirs? (e.g., a Teacher can grade students in their class, not any class in the school; a Parent can view their child, not any student)

Permissions are defined as a static matrix per role per resource-action (`students:read`, `grades:write`, `fees:approve`, etc.) rather than hardcoded scattered checks — makes it auditable and easy to extend when new roles appear.

---

## 4. Database Design (PostgreSQL via Prisma)

### 4.1 Global (platform-level) entities
- **School** — id, name, subdomain/code, address, contact, subscriptionPlan, status (active/suspended/trial), createdAt
- **Subscription/Plan** — plan tiers, feature limits (max students, max staff), billing cycle, price
- **PlatformAdmin** — Super Admin accounts
- **PlatformAuditLog** — cross-school actions (school onboarded, suspended, plan changed)

### 4.2 Tenant-scoped entities (every table below carries `schoolId`)

**Identity & People**
- **User** — id, schoolId, email, phone, passwordHash, role, status, lastLoginAt
- **Student** — links to User, admissionNumber, dateOfBirth, classId, sectionId, guardianIds
- **Teacher** — links to User, staffId, subjectsAssigned, employmentDate
- **Guardian/Parent** — links to User, linked to one or more Students (many-to-many, since siblings share a parent)

**Academic Structure**
- **AcademicYear** — id, schoolId, name (e.g. "2026/2027"), startDate, endDate, isCurrent
- **Class/Grade** — e.g. "JSS1", "Primary 4"
- **Section** — e.g. "JSS1 A", "JSS1 B" (a subdivision of Class)
- **Subject** — name, code
- **ClassSubjectTeacher** — join table: which teacher teaches which subject in which class/section

**Attendance & Academics**
- **Enrollment** — Student to Class/Section to AcademicYear (a student's placement per year)
- **Attendance** — date, studentId, classId, status (present/absent/late), markedBy
- **Exam/Assessment** — name, type (CA/exam/quiz), academicYear, term
- **Result/Grade** — studentId, examId, subjectId, score, remarks
- **Timetable** — classId, subjectId, teacherId, dayOfWeek, startTime, endTime

**Finance**
- **FeeStructure** — classId, academicYear, feeType, amount
- **Invoice** — studentId, amount, dueDate, status
- **Payment** — invoiceId, amountPaid, method, reference, paidAt

**Communication**
- **Announcement** — schoolId, audience (all/class/role), title, body, publishedAt
- **Message/Notification** — senderId, recipientId/recipientGroup, content, readAt

**Operational**
- **AuditLog** — schoolId, userId, action, entity, entityId, timestamp (who did what — critical for a school system, since grade disputes and fee disputes will happen)

### 4.3 Indexing strategy
- Every tenant table: composite index starting with `schoolId` (e.g. `(schoolId, classId)`, `(schoolId, studentId, academicYearId)`) — this is what keeps queries fast as the platform scales to hundreds of schools sharing one table.
- Unique constraints scoped per school where relevant (e.g. `admissionNumber` unique within a school, not globally).

---

## 5. API Structure

**Convention:** versioned, resource-based REST — `/api/v1/...`

```
/api/v1/auth/*                 - login, refresh, logout, password reset
/api/v1/platform/*             - Super Admin only: schools, subscriptions, billing
/api/v1/schools/me             - current user's school info (schoolId from JWT, not URL)
/api/v1/users/*                - user management (scoped to caller's school automatically)
/api/v1/students/*
/api/v1/teachers/*
/api/v1/guardians/*
/api/v1/classes/*
/api/v1/subjects/*
/api/v1/attendance/*
/api/v1/exams/*
/api/v1/results/*
/api/v1/timetable/*
/api/v1/fees/*
/api/v1/payments/*
/api/v1/announcements/*
/api/v1/notifications/*
```

**Deliberate design choice:** notice there's no `/schools/:schoolId/students` pattern. The school context always comes from the authenticated user's JWT, never from a URL parameter — this closes off an entire class of bugs/attacks where a user edits a URL to peek at another school's data (IDOR). Only the Super Admin's `/platform/*` routes take an explicit `schoolId`, since impersonation/management across schools is their whole job.

**Standard response envelope** (consistent across every endpoint):
```
Success: { success: true, data: {...}, meta: { page, pageSize, total } }
Error:   { success: false, error: { code, message, details } }
```

**Cross-cutting conventions:** pagination (`?page=&limit=`), filtering/sorting query params, consistent HTTP status codes (200/201/400/401/403/404/409/422/500), request-ID header for tracing.

---

## 6. Authentication & Authorization Flow

**Tokens:**
- **Access token** (JWT, ~15 min expiry) — payload: `{ userId, schoolId, role, tokenVersion }`
- **Refresh token** (opaque or JWT, ~30 days) — stored httpOnly on web/hashed in DB; on Flutter, stored in secure storage (`flutter_secure_storage`), never in `SharedPreferences` plaintext
- **Refresh token rotation**: each refresh issues a new refresh token and invalidates the old one (detects token theft if an old one is reused)
- **`tokenVersion`** on the User table — bumping it (on password change or forced logout) instantly invalidates all existing access tokens platform-wide for that user, without needing a token blacklist

**Login flow:**
1. User submits email/phone + password (no separate "school picker" needed — the email/phone lookup already resolves which school and role the account belongs to, since each account belongs to one school)
2. Server verifies password (bcrypt/argon2), issues access + refresh token pair
3. Client stores tokens securely, attaches access token as `Authorization: Bearer <token>` on every request

**Per-request middleware chain (in order):**
1. `verifyAccessToken` — validate signature + expiry
2. `attachTenantContext` — extract schoolId/role/userId from token payload onto the request object
3. `requireRole([...])` — coarse-grained: is this role even allowed to hit this route?
4. `enforceOwnership` (per-route, where needed) — fine-grained: does this record actually belong to this user/school?
5. Route handler — queries automatically scoped via the tenant-aware Prisma layer

**Password reset:** OTP-to-email or SMS, short-lived (10 min), single-use, rate-limited per account.

**Optional but recommended for School Admin + Super Admin:** TOTP-based 2FA, since these roles can see/change the most sensitive data.

---

## 7. Folder Structure

### 7.1 Backend (Node.js + Express + Prisma)

```
school-sms-api/
  prisma/
    schema.prisma
    migrations/
  src/
    config/              (env loading, constants)
    middleware/
      auth.middleware.js
      tenant.middleware.js
      role.middleware.js
      error.middleware.js
      rateLimiter.middleware.js
    modules/              (feature-first, not layer-first)
      auth/
        auth.controller.js
        auth.service.js
        auth.routes.js
        auth.validation.js
      students/
      teachers/
      classes/
      attendance/
      exams/
      fees/
      announcements/
      platform/            (Super Admin-only module)
    shared/
      prisma.client.js
      logger.js
      errors.js
      utils/
    routes/
      index.js              (mounts all module routers under /api/v1)
    app.js
  tests/
  .env.example
  package.json
  server.js
```

Feature-first (not global `controllers/`, `models/`, `routes/` split) — when a module grows (e.g. `fees`), everything related lives together, which scales much better than hunting across three top-level folders as the project grows over many months.

### 7.2 Frontend (Flutter)

```
lib/
  core/
    constants/
    theme/
    network/                (Dio client, interceptors: auth header, refresh)
    errors/
    utils/
  features/                  (feature-first, mirrors backend modules)
    auth/
      data/                   (API calls, models)
      domain/                 (entities, use-cases - optional, if going full clean arch)
      presentation/            (screens, widgets, state: Bloc/Riverpod/Provider)
    dashboard/
      admin/
      teacher/
      student/
      parent/
    students/
    attendance/
    exams/
    fees/
    announcements/
  shared/
    widgets/                  (reusable UI components)
    models/                   (shared DTOs)
  routing/
    app_router.dart            (role-aware routing: redirect based on JWT role)
  main.dart
```

One app, role-aware routing — after login, the router reads the role from the decoded JWT/stored session and routes to the appropriate dashboard shell. Much easier to maintain than four separate Flutter apps, and lets you ship one build to all user types.

---

## 8. Security Checklist

- Tenant isolation: `schoolId` always server-derived from JWT, never client-supplied — the #1 rule, repeated because it's the #1 place multi-tenant SaaS apps get breached.
- Password hashing: bcrypt or argon2, never plain/reversible.
- Input validation: schema validation (zod or Joi) on every request body before it touches the database.
- Rate limiting: especially on `/auth/login`, `/auth/reset-password` (brute-force protection).
- CORS: explicit allowlist of your Flutter app's origins, not `*`.
- Helmet.js: standard security headers.
- SQL injection: Prisma parameterizes queries by default — avoid raw SQL string concatenation if you ever drop to `$queryRaw`.
- File uploads (student photos, documents): validate MIME type and size server-side, store in object storage (not the DB), scan filenames to prevent path traversal.
- Secrets: `.env` locally, Render's environment variable dashboard in production — never committed to git.
- Audit logging: every grade change, fee waiver, and record deletion logged with who/when — schools will have disputes, and you'll need this.
- HTTPS everywhere: Render provides this by default on both the API and any static assets.

---

## 9. Deployment Structure (Render)

```
Render Project
  Web Service: school-sms-api (Node/Express)
    Build: npm install && npx prisma generate && npx prisma migrate deploy
    Start: node server.js
    Env vars: DATABASE_URL, JWT_SECRET, JWT_REFRESH_SECRET, NODE_ENV, ...
  PostgreSQL: school-sms-db (Render managed Postgres)
  (Optional, later) Redis: for rate-limiting store / caching hot queries
```

- **Environments**: separate staging and production Render services plus separate databases, so schema migrations and new modules can be tested on staging before going live for real schools.
- **CI/CD**: GitHub to Render auto-deploy on push to `main` (production) / `staging` branch, with `prisma migrate deploy` run automatically as part of the build step (never `prisma migrate dev` in production).
- **Flutter app**: built separately (not hosted on Render) — distributed via Play Store/App Store or internal APK for now; uses build flavors/environment config to point at either the staging or production API URL.
- **Monitoring**: Render's built-in logs to start; add Sentry (free tier is fine early on) for structured error tracking on both API and Flutter once you have real users.

---

## What's next

This document is the map — once you're ready, send me the first module to actually build. I'd suggest starting with **Auth + Users**, since every other module depends on it: `schema.prisma` models, the auth middleware chain, and the Flutter login/token-storage flow. We build one module at a time from here, same approach as the VTU project.
