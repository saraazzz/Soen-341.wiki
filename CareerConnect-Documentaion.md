Here is a complete, copy-paste-ready draft for your GitHub Wiki:

---

# CareerConnect — Project Wiki

## 1. Project Overview
**CareerConnect** is a full-stack job search and application tracking platform built for **SOEN 341**. It connects **Job Seekers** and **Employers** with role-based dashboards, resume management, AI-powered resume feedback and job matching, and real-time notifications.

### Tech Stack
* **Backend:** Node.js (22.x), Express 5, `express-session` (`memory` locally / `express-mysql-session` in production), `multer`, `bcrypt`
* **Frontend:** Vanilla HTML5, CSS3, JavaScript, Bootstrap Icons
* **Database:** MySQL 8.0+ (local) / TiDB Cloud Starter (hosted)
* **File Storage:** Local private directories (development) / Cloudflare R2 private bucket (hosted)
* **AI Integration:** Google Gemini API (`gemini-flash-lite-latest`)
* **Testing & CI:** Jest, Supertest, Node.js built-in test runner (`node --test`), GitHub Actions

## System Architecture

```mermaid
flowchart LR
    Browser["Browser (HTML / CSS / Vanilla JS)"] --> Express["Express 5 Server (server.js / index.js)"]
    Express --> Auth["Session & Auth (express-session)"]
    Express --> Routes["API Routes (feedback, job-matching, resumes, cloud-profile)"]
    Express --> DB[("MySQL / TiDB Cloud")]
    Routes --> DB
    Routes --> Gemini["Google Gemini API"]
    Routes --> R2["Cloudflare R2 / Local Private Storage"]
    Express --> External["External Job Boards (Remotive & Arbeitnow)"]
```

### Layers
* **Frontend (`public/`):** Static HTML/CSS/JS pages served by Express (or Vercel CDN) communicating with the backend via `fetch` (`/api/*`).
* **Backend (`server/`):** Express 5 server handling authentication, role-based access control (`job_seeker` / `employer`), job/application workflows, notifications, and background deadline archiving.
* **AI Services (`server/ai/`, `server/routes/`):** Shared resume reader (PDF, DOC, DOCX) and Gemini client with schema validation, rate limiting, and timeouts for Resume Feedback, CV Match Scoring, and Job Matching.
* **Data & Storage:** MySQL 8+ / TiDB for relational data and sessions, paired with local private directories (dev) or private Cloudflare R2 buckets (production) for resumes and avatars.

---

## 2. Local Setup & Installation

### Prerequisites
* **Node.js 22+** (`node -v`)
* **MySQL 8.0+** running locally

### Steps
1. **Install dependencies:**
   ```bash
   cd new_code
   npm install
   ```
2. **Configure environment variables:**
   Copy `new_code/.env.example` to `new_code/.env` and fill in your local credentials:
   * `DB_HOST=localhost`, `DB_PORT=3306`, `DB_USER=root`, `DB_PASSWORD=...`, `DB_NAME=recruiting_website`
   * `GEMINI_API_KEY=...` *(required for AI Resume Feedback & AI Job Matching)*
   * `GEMINI_MODEL=gemini-flash-lite-latest` *(optional)*
3. **Initialize the database:**
   For a brand-new database, import `new_code/database.sql` once, then run all numbered migrations in order (`001` through `007`). For an existing database, run only pending migrations:
   ```sql
   SOURCE new_code/migrations/001_add_applications_and_resume_path.sql;
   SOURCE new_code/migrations/002_link_submitted_application_resumes.sql;
   SOURCE new_code/migrations/003_archive_job_postings.sql;
   SOURCE new_code/migrations/004_create_notifications.sql;
   SOURCE new_code/migrations/004_optional_posting_deadlines.sql;
   SOURCE new_code/migrations/005_job_seeker_match_profile.sql;
   SOURCE new_code/migrations/006_deprecate_deadline.sql;
   SOURCE new_code/migrations/007_add_resume_owner.sql;
   ```
   *(Optional: run `SOURCE new_code/deployment/sessions.sql;` if testing `SESSION_STORE=mysql`.)*
4. **Verify schema & start the server:**
   ```bash
   npm run check:database
   npm start
   ```
   Open `http://localhost:3000`.

---

## 3. Features & User Flows

### Job Seekers
* **Profile & Skills:** Edit personal/contact info (with phone/postal formatting and optional city geolocation), upload profile picture, manage flexible custom skill tags + quick suggestions, and upload/preview/remove a resume (PDF, DOC, DOCX) or build one in the **Resume Builder**.
* **Job Discovery & Online Jobs:** Search and filter open postings (Location, Employment Type including Hybrid, Category, Company, Date Posted), and optionally load live remote postings from **Remotive** and **Arbeitnow**.
* **CV Match Scoring:** Click **"Score jobs against my CV"** on the Jobs page to score open postings (`0–100`) against your uploaded resume and sort by **Best match**.
* **AI Resume Feedback:**
  * **General feedback** on your Profile page (overall score, strengths, suggested edits, ATS tips).
  * **Job-specific feedback** on any Job Detail page before applying (includes job match score and gaps vs. the posting).
* **AI Job Matching:** Get tailored job recommendations based on skills, education, experience, preferences, and resume.
* **Applications & Notifications:** Apply with your profile resume or upload a new resume, track application statuses (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`), view analytics, and receive notifications.

### Employers
* **Company Profile & Dashboard:** Manage company details and view posting/applicant summaries.
* **Job Management:** Create, edit, and archive job postings, with optional application deadlines (auto-archived when expired).
* **Applicant Review:** Filter applicants by job posting and status, view submitted application details, download private submitted resumes, and update application statuses.

---

## 4. Database Schema Overview
* `users` — Accounts (`id`, `email`, `password`, `role`)
* `job_seeker_profiles` & `employer_profiles` — Role-specific profile info and file references
* `job_seeker_skills` — Custom skills per job seeker
* `job_seeker_match_profile` — Education, experience, and job-search preferences for AI matching
* `jobs` — Job postings (`archived_at`, `deadline_at`)
* `applications` — Submitted applications, status, cover notes, and private submitted resume snapshots
* `notifications` — User notifications (`new_application`, `status_update`, `interview_invite`, `job_offer`, `deadline_reminder`)
* `resumes` — Saved Resume Builder documents scoped by `user_id`
* `sessions` — MySQL session store table (used in production when `SESSION_STORE=mysql`)

---

## 5. Testing & AI Evaluation
* **Automated Tests:**
  ```bash
  cd new_code
  npm test
  ```
  Runs the Jest + Supertest API/unit suites (`tests/`) and Node's built-in unit/acceptance suites (`test/`).
* **AI Safety & Limits:**
  * AI Resume Feedback enforces a **10 requests/user/hour** rate limit (`FEEDBACK_RATE_LIMIT_MAX`) and a **45-second** request timeout (`GEMINI_TIMEOUT_MS`).
  * Prompts and JSON outputs are validated against strict schemas and evaluated using fictional test resumes (`new_code/evaluation/`).

---

## 6. Hosted Deployment (Vercel + TiDB + Cloudflare R2)
* **Vercel:** Root directory `new_code`, Node `22.x`, serverless entry `index.js`, daily maintenance cron in `vercel.json` (`/api/internal/maintenance`).
* **Database:** MySQL-compatible TiDB Cloud with `DB_SSL=true` and `SESSION_STORE=mysql`.
* **Storage:** Private Cloudflare R2 bucket (`FILE_STORAGE=r2`) serving authorized downloads via short-lived signed URLs.

---

## 7. Team & Sprint Documentation
* **Sprint Planning & Logs:** See `Sprint planning.md`, `Contribution_Logs/`, and `AI_Log/` in the repository for sprint-by-sprint breakdowns, individual contributions, and AI usage records.
