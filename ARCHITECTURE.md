# Government Job Aspirants App — Architecture & Data Design

## High-Level System Architecture

### Goals
- **Mobile-first, low bandwidth**: prioritize lightweight payloads and server-side rendering (SSR) for first paint.
- **Authoritative data only**: ingest from official government sources; no private aggregators.
- **Scalable**: handle millions of users and daily spikes around major exams/results.
- **SEO-friendly**: search engines can index job listings and official updates.

### Proposed Stack
- **Frontend**: Next.js (React) with SSR/ISR for SEO and performance.
- **Backend**: Node.js with NestJS (structured modules, background jobs, validation, scalability).
- **Database**: **PostgreSQL** (primary). Justification: strong relational integrity for structured job/exam data, robust indexing for search/filter, support for JSONB for flexible metadata, and excellent analytics capabilities.
- **Search**: PostgreSQL full-text search (initial). Optional: Elasticsearch/OpenSearch when scale requires advanced search.
- **Caching**: Redis (popular listings, job detail pages, and user preferences).
- **Storage**: Object storage (S3/GCS) for PDFs; only store links to official sources (do not host unless permitted).
- **Background Jobs**: BullMQ (Redis) or NestJS schedule for reminders and data updates.
- **Notifications**: Push (Firebase Cloud Messaging) + Email (SES/SendGrid) — design only.

### Logical Architecture
1. **Frontend (Next.js)**
   - SSR/ISR pages: `/jobs`, `/jobs/[id]`, `/exams/[id]`, `/content/[id]`
   - Minimal UI, accessible, low-bundle JS.
   - Cached API responses for quick rendering.
2. **Backend (NestJS)**
   - Modules: Job, Exam, Content, User, Notification, Search, Admin (ingestion).
   - Data ingestion from official sources (manual admin + semi-automated scrapers that only pull official pages).
3. **Data Layer (PostgreSQL)**
   - Relational models with indexes for filters & search.
   - JSONB for eligibility criteria and source metadata.
4. **Background Jobs**
   - Daily reminder scheduler.
   - Periodic sync check for official sources.
5. **Observability**
   - Structured logging, error tracking, and audit trails for data sources.

## Database Schema (PostgreSQL)

> Types use `UUID` for IDs, `TIMESTAMPTZ` for dates, and `TEXT` for variable strings.

### 1) `users`
- `id` UUID PK
- `email` TEXT UNIQUE NULL
- `phone` TEXT UNIQUE NULL
- `password_hash` TEXT NULL (if password auth; otherwise OAuth)
- `name` TEXT NULL
- `created_at` TIMESTAMPTZ
- `updated_at` TIMESTAMPTZ
- `notification_opt_in` BOOLEAN DEFAULT true
- `reminder_preferences` JSONB (e.g., `{ "days_before": [7,3,1], "exam": true, "result": true }`)

### 2) `exams`
- `id` UUID PK
- `name` TEXT (e.g., "UPSC CSE")
- `category` TEXT (UPSC / SSC / Banking / State / Defence / Teaching)
- `level` TEXT (National / State)
- `conducting_body` TEXT
- `official_site_url` TEXT
- `created_at` TIMESTAMPTZ
- `updated_at` TIMESTAMPTZ

### 3) `jobs`
- `id` UUID PK
- `title` TEXT
- `organization` TEXT
- `exam_id` UUID FK -> `exams.id`
- `category` TEXT
- `state` TEXT NULL (for State PSCs)
- `eligibility` JSONB (education, age, category)
- `official_notification_url` TEXT
- `official_application_url` TEXT
- `application_start_date` TIMESTAMPTZ NULL
- `application_end_date` TIMESTAMPTZ NULL
- `exam_dates` JSONB (array of dates)
- `result_date` TIMESTAMPTZ NULL
- `status` TEXT (Upcoming / Open / Closed / Result Declared)
- `source_metadata` JSONB (official source detail)
- `created_at` TIMESTAMPTZ
- `updated_at` TIMESTAMPTZ

### 4) `job_updates`
- `id` UUID PK
- `job_id` UUID FK -> `jobs.id`
- `type` TEXT (Admit Card / Result / Corrigendum / Date Change)
- `title` TEXT
- `official_url` TEXT
- `published_at` TIMESTAMPTZ
- `created_at` TIMESTAMPTZ

### 5) `content`
- `id` UUID PK
- `exam_id` UUID FK -> `exams.id` NULL
- `title` TEXT
- `content_type` TEXT (Syllabus / Previous Paper / Study Resource)
- `difficulty` TEXT (Beginner / Intermediate / Advanced)
- `is_paid` BOOLEAN DEFAULT false
- `url` TEXT
- `tags` TEXT[]
- `created_at` TIMESTAMPTZ
- `updated_at` TIMESTAMPTZ

### 6) `saved_jobs`
- `id` UUID PK
- `user_id` UUID FK -> `users.id`
- `job_id` UUID FK -> `jobs.id`
- `created_at` TIMESTAMPTZ

### 7) `notifications`
- `id` UUID PK
- `user_id` UUID FK -> `users.id`
- `job_id` UUID FK -> `jobs.id` NULL
- `exam_id` UUID FK -> `exams.id` NULL
- `type` TEXT (Deadline / Exam / AdmitCard / Result)
- `scheduled_for` TIMESTAMPTZ
- `sent_at` TIMESTAMPTZ NULL
- `status` TEXT (Pending / Sent / Failed)
- `channel` TEXT (Push / Email)
- `payload` JSONB
- `created_at` TIMESTAMPTZ

### 8) `user_exam_interests`
- `id` UUID PK
- `user_id` UUID FK -> `users.id`
- `exam_id` UUID FK -> `exams.id`
- `created_at` TIMESTAMPTZ

### Indexing Strategy (High Level)
- `jobs(status, application_end_date)` for deadline filters.
- `jobs(category, state)` for category/state filtering.
- `jobs` full-text index on `title`, `organization` for keyword search.
- `content(exam_id, content_type, difficulty)`.
- `notifications(scheduled_for, status)` for reminder worker.

## Core API Endpoints (REST)

### Public (SEO-friendly)
- `GET /api/jobs` — list jobs with filters (category, state, status, qualification).
- `GET /api/jobs/:id` — job detail.
- `GET /api/exams` — list exams.
- `GET /api/exams/:id` — exam detail + related jobs.
- `GET /api/content` — content listing with filters.

### Authenticated
- `POST /api/users` — register.
- `POST /api/auth/login` — login.
- `GET /api/users/me` — profile.
- `PATCH /api/users/me` — update reminder preferences + opt-in.
- `POST /api/users/me/saved-jobs` — save job.
- `DELETE /api/users/me/saved-jobs/:id` — remove saved job.
- `POST /api/users/me/exams` — follow exam.
- `DELETE /api/users/me/exams/:id` — unfollow exam.

### Notification & Reminder Triggers
- `POST /api/notifications/trigger` — internal endpoint for scheduler to enqueue notifications.
- `GET /api/notifications` — user notification history.

### Admin / Ingestion (restricted)
- `POST /api/admin/jobs` — create job from official data.
- `PATCH /api/admin/jobs/:id` — update job info.
- `POST /api/admin/job-updates` — attach official updates.
- `POST /api/admin/content` — add content.

## Reminder & Alert Logic (Pseudo-code)

```
for each job in jobs where status in ("Open", "Upcoming"):
    if job.application_end_date exists:
        for day_offset in user.reminder_preferences.days_before:
            scheduled_date = job.application_end_date - day_offset
            if scheduled_date >= today:
                enqueue_notification(user, job, "Deadline", scheduled_date)

    if job.exam_dates exists:
        for exam_date in job.exam_dates:
            for day_offset in user.reminder_preferences.days_before:
                scheduled_date = exam_date - day_offset
                enqueue_notification(user, job, "Exam", scheduled_date)

for job_updates where type in ("Admit Card", "Result"):
    notify_all_subscribers(job_update)
```

**Notification Channels**
- **Push**: FCM topic per exam/category.
- **Email**: Batch sending using provider API.

## Data Integrity Rules
- Only store **official URLs** in `official_*` fields.
- All ingestion must preserve original source links in `source_metadata`.
- Prevent duplicates: unique constraint on (`title`, `organization`, `application_end_date`).
- Updates from official sources only; no third-party links.

## Scalability & Performance
- Use ISR for job list and detail pages.
- Cache popular responses in Redis for 5–15 minutes.
- Paginate all lists; keep payloads small.
- Use `etag`/`last-modified` for client caching.

## Assumptions & Known Data Gaps
- Some exams may not publish structured dates; these will be “TBD.”
- Official sites may change or provide inconsistent formats; manual review required.
- Not all notifications are available via machine-readable feeds; alerts may be delayed.

## Future Monetization Hooks (Non-Intrusive)
- Premium reminders (SMS/WhatsApp) as opt-in.
- Personalized preparation packs (paid, clearly labeled).
- Partner courses with strict quality control and “official source” disclaimers.

