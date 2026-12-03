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
 
---
 
## 2. System Architecture
 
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
 
### Repository Structure
```text
/
├── new_code/
│   ├── public/            # Frontend: HTML, CSS, vanilla JS
│   ├── server/            # Backend: routes, auth, notifications
│   │   └── ai/            # Gemini client, resume reader, schema validation
│   ├── tests/             # Jest + Supertest API/unit tests
│   ├── test/              # node --test unit/acceptance tests
│   ├── evaluation/        # AI evaluation (fictional test resumes)
│   ├── migrations/        # Numbered SQL migrations (001-007)
│   ├── deployment/        # sessions.sql and hosted deployment config
│   ├── database.sql       # Base schema
│   ├── server.js / index.js
│   └── vercel.json
├── .github/workflows/     # CI workflow(s)
├── Contribution_Logs/     # Individual contribution records
├── AI_Log/                # AI usage records
├── Sprint planning.md
└── [TODO: meeting minutes folder, if any]
```
 
---
 
## 3. Local Setup & Installation
 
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
 
## 4. Features & User Flows
 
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
 
## 5. Database Schema Overview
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
 
## 6. Development Workflow
 
> Fill in the bracketed items with what your team actually did, so the wiki matches the repo you demo.
 
### Branching Strategy
* `main` — stable, deployable code. [TODO: confirm it is protected / requires PR review]
* `develop` — [TODO: integration branch, if used]
* `feature/<short-name>` — one branch per user story or task, merged by pull request.
 
### Sprints, Milestones & Project Board
* One GitHub **Milestone** per sprint (Sprint 1–4); each issue is assigned to the milestone of the sprint it belongs to.
* The **Project Board** has columns: [TODO: To Do / In Progress / Review / Done].
* Sprint plans and retrospectives: see `Sprint planning.md`.
 
### User Stories → Tasks
Each **user story** issue is broken into **task** issues, linked using "Part of #<story>" or a task list in the story. Pull requests reference their issue with `Closes #<n>`.
 
*Example:* [TODO: pick one story, e.g. "As a job seeker, I can get AI feedback on my resume" → its task issues → the PR that closed them]
 
### Labels
| Label | Used for |
|---|---|
| `user story` | A feature written from a user's point of view |
| `task` | A work item that implements part of a story |
| `bug` | Defects found during development or testing |
| `acceptance test` | Issues covering acceptance-test work |
| `AI feature` | Anything involving Gemini or AI evaluation |
| `priority: high/medium/low` | Scheduling urgency |
 
[TODO: adjust to the labels your repo really uses]
 
### Pull Request & Review Practice
* Every change goes through a pull request linked to an issue.
* At least one reviewer **other than the author** must approve before merging.
* **CI must pass** before merge.
* Reviewer comments are addressed with follow-up commits on the same branch.
* *Representative example (AI feature):* [TODO: link the PR, e.g. AI Resume Feedback]
 
### Discussions & Decisions
Team decisions are recorded in [TODO: GitHub Discussions / issue comment threads / meeting minutes folder].
 
---
 
## 7. Testing & AI Evaluation
 
### Running the Tests
```bash
cd new_code
npm test
```
Runs the Jest + Supertest API/unit suites (`tests/`) and Node's built-in unit/acceptance suites (`test/`).
 
### Example Tests
| Type | Test | What it verifies |
|---|---|---|
| Unit | [TODO: file / test name] | [TODO: e.g. the Gemini response validator rejects JSON that doesn't match the schema] |
| Acceptance | [TODO: file / test name] | [TODO: e.g. a job seeker can apply to a posting and the employer sees the application] |
 
### AI Feature Coverage (edge cases & failure handling)
* Malformed or schema-invalid Gemini JSON is rejected.
* Gemini request **timeout** (`GEMINI_TIMEOUT_MS`, 45 s) returns a handled error.
* **Rate limit** of 10 requests/user/hour (`FEEDBACK_RATE_LIMIT_MAX`) is enforced.
* Missing, unreadable, or unsupported resume files are handled gracefully.
* Prompts and outputs are evaluated against fictional test resumes (`new_code/evaluation/`).
 
[TODO: tick off the items above that your tests really cover and add any others]
 
---
 
## 8. CI Pipeline (GitHub Actions)
 
The workflow lives in `.github/workflows/` and runs on [TODO: push / pull request]. Stages:
 
1. **Build / setup:** check out the repo, install Node 22, run `npm ci` in `new_code`.
2. **Database provisioning:** start a **MySQL 8.0** service container (with a health check), create the schema from `database.sql`, apply migrations `001`–`007`, and load `deployment/sessions.sql`.
3. **Schema & session checks:** `npm run check:database` verifies the schema; `npm run test:sessions` verifies MySQL session persistence.
4. **Automated tests:** `npm test` (Jest + Supertest and `node --test`).
5. **Static analysis:** [TODO: add and document, e.g. ESLint (`npm run lint`) or CodeQL, and where results appear (job log or Security tab)].
 
**Example of a fixed issue:** [TODO: one static-analysis or CI failure that was found and resolved, with the PR/run link]
 
---
 
## 9. Hosted Deployment (Vercel + TiDB + Cloudflare R2)
* **Vercel:** Root directory `new_code`, Node `22.x`, serverless entry `index.js`, daily maintenance cron in `vercel.json` (`/api/internal/maintenance`).
* **Database:** MySQL-compatible TiDB Cloud with `DB_SSL=true` and `SESSION_STORE=mysql`.
* **Storage:** Private Cloudflare R2 bucket (`FILE_STORAGE=r2`) serving authorized downloads via short-lived signed URLs.
 
---
 
## 10. Team & Contributions
* **Sprint Planning & Logs:** See `Sprint planning.md`, `Contribution_Logs/`, and `AI_Log/` for sprint-by-sprint breakdowns, individual contributions, and AI usage records.
* **Member responsibilities:**
 
| Member | Responsibilities across sprints |
|---|---|
| [TODO] | [TODO] |
 
* Commit counts, lines added/deleted, and activity over time: GitHub **Insights → Contributors**. Merged PRs and closed issues: **Insights → Pulse**.
 