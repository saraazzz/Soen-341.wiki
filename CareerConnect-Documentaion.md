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
    Routes --> DB[("MySQL / TiDB Cloud")]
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
│   ├── migrations/        # Numbered SQL migrations
│   ├── deployment/        # sessions.sql and hosted deployment config
│   ├── database.sql       # Base schema
│   ├── server.js / index.js
│   └── vercel.json
├── .github/workflows/     # GitHub Actions workflow(s)
├── Contribution_Logs/     # Individual contribution records
├── AI_Log/                # AI usage records
├── Sprint planning.md
└── minutes/               # Sprint meeting minutes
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
   For a brand-new database, import `new_code/database.sql` once, then run all numbered migrations in order. For an existing database, run only pending migrations:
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
* `applications` — Submitted application status, cover notes, and private submitted-resume snapshots
* `notifications` — User notifications (`new_application`, `status_update`, `interview_invite`, `job_offer`, `deadline_reminder`)
* `resumes` — Saved Resume Builder documents scoped by `user_id`
* `sessions` — MySQL session store table (used in production when `SESSION_STORE=mysql`)

---

## 6. Development Workflow

### Branching Strategy
* `main` — The default integration/release branch. The team process documents that work should be submitted through pull requests and reviewed before merging. A GitHub branch-protection rule could not be verified, so enforcement should not be assumed.
* `develop` — Not used; no `develop` branch was present among the repository's local or remote branches when this wiki was prepared.
* Feature, bug-fix, and documentation work uses focused branches and is submitted to `main` by pull request. The repository also contains older named feature branches.

### Sprints, Milestones & Project Board
* The project uses Sprint 1–4 milestones; issues are assigned to the sprint they belong to.
* The Sprint 1 `Team Process.md` describes the workflow states as **Backlog → Ready → In Progress → In Review → Done**. Sprint 4 meeting minutes confirm an **Out of scope** grouping for deferred issues. The live board's complete current status-column configuration could not be verified because project-board read access was unavailable.
* Sprint plans and retrospectives: see `Sprint planning.md` and the `minutes/` directory.

### User Stories → Tasks
User stories and task work are tracked in GitHub Issues. Tasks may be checklist items in a story or separate linked issues; pull requests link the issue they implement, often with a closing keyword.

*Example:* [US-10: AI-Assisted Resume Feedback (#18)](https://github.com/saraazzz/Soen-341/issues/18) lists Tasks 10.1–10.3 in its description. Its acceptance-test issues are [#53](https://github.com/saraazzz/Soen-341/issues/53) and [#54](https://github.com/saraazzz/Soen-341/issues/54). The merged [AI resume feedback PR #88](https://github.com/saraazzz/Soen-341/pull/88) added support for resume feedback across PDF, DOC, and DOCX resumes. The story still has an unchecked task in its issue description, so the PR should not be read as proof that every original checklist item was completed.

### Labels
The repository's GitHub labels at the time of review are:

| Label | Repository description |
|---|---|
| `accessibility` | Barrier affecting people with disabilities |
| `bug` | Something isn't working |
| `documentation` | Improvements or additions to documentation |
| `duplicate` | This issue or pull request already exists |
| `enhancement` | New feature or request |
| `good first issue` | Good for newcomers |
| `help wanted` | Extra attention is needed |
| `invalid` | This doesn't seem right |
| `question` | Further information is requested |
| `wontfix` | This will not be worked on |
| `sprint-1` | Sprint 1 tracking label; no description is configured |
| `acceptance-test` | Acceptance-test tracking label; no description is configured |

Labels such as `user story`, `task`, `AI feature`, and `priority: high/medium/low` were not in the repository's label list at review time.

### Pull Request & Review Practice
The team's `Team Process.md` documents the following practice: work is done on a focused branch, a pull request targets `main` and links the relevant issue, at least one teammate reviews it, the author addresses requested changes, and a teammate normally merges it after approval. The repository has GitHub Actions configured for `main` pushes and pull requests targeting `main`; the live branch-protection enforcement could not be verified.

* **Representative AI-feature example:** [PR #88 — AI resume feedback for PDF, DOC, and DOCX](https://github.com/saraazzz/Soen-341/pull/88) (merged).

### Discussions & Decisions
Team decisions are recorded in the `minutes/` folder and in relevant GitHub issue/PR discussions. Sprint 4 scope decisions are recorded in [Meeting 4](minutes/sprint-4/meeting-4.md); the related issues remain linked there.

---

## 7. Testing & AI Evaluation

### Running the Tests
```bash
cd new_code
npm test
```
Runs the Jest + Supertest API/unit suites (`tests/`) and Node's built-in unit/acceptance suites (`test/`).

### AI Feature Coverage (edge cases & failure handling)
The tests cover the following cases:
* **Malformed or invalid Gemini output:** malformed/truncated JSON, invalid shapes, missing required fields, and out-of-range values are rejected (`tests/ai-shared.test.js`, `tests/feedback-failures.test.js`).
* **Gemini timeouts and provider failures:** timeout, network, rate-limit, unavailable-service, and invalid-configuration errors are handled (`tests/ai-shared.test.js`, `tests/feedback-failures.test.js`).
* **Per-user feedback rate limiting:** the limit and user isolation are tested. The limit test overrides the configured maximum to two requests to exercise the boundary; production configuration defaults to ten requests per user per hour.
* **Resume input failures:** missing resumes/files, unsupported types, oversized files, and unreadable Word documents are covered (`tests/ai-shared.test.js`, `tests/feedback-failures.test.js`).
* **Fictional-resume evaluation:** `new_code/evaluation/` contains fictional cases and saved evaluation results. The real-model output review is a separate manual evaluation; mocked CI tests only verify the evaluation tooling and do not establish the quality of live Gemini responses.

Additional tests check that logs do not expose resume contents or API keys and that users do not consume another user's rate-limit allowance.

---

## 8. CI Pipeline (GitHub Actions)

The workflow is `.github/workflows/careerconnect.yml`. It runs on pushes to `main` and pull requests targeting `main`. Stages:

1. **Build / setup:** check out the repository, install Node 22, and run `npm ci` in `new_code`.
2. **Syntax checks:** run `node --check` on selected backend files and frontend JavaScript.
3. **Database provisioning:** start a **MySQL 8.0** service container with a health check, create the schema from `database.sql`, apply the numbered migrations, and load `deployment/sessions.sql`.
4. **Schema & session checks:** `npm run check:database` verifies the schema; `npm run test:sessions` verifies MySQL session persistence.
5. **Automated tests:** `npm test` runs Jest + Supertest and `node --test`.

**Static analysis:** The checked-in workflow runs JavaScript syntax checks, but does not run ESLint or CodeQL. Aminata demonstrated ESLint during the Sprint 4 review, and local result reports record 146 baseline errors and 139 final errors with zero warnings (`new_code/reports/static-analysis/`). ESLint was not a CI stage in the workflow checked for this wiki.

**Example of a fixed issue:** The available static-analysis cleanup is in [PR #116](https://github.com/saraazzz/Soen-341/pull/116), which was still open when checked. Its report records seven fewer ESLint errors, but the PR is not merged and therefore is not described here as a fix already delivered on `main`. No merged CI/static-analysis failure with a verifiable resolving PR or run was identified in the records reviewed.

---

## 9. Hosted Deployment (Vercel + TiDB + Cloudflare R2)
* **Vercel:** Root directory `new_code`, Node `22.x`, serverless entry `index.js`, daily maintenance cron in `vercel.json` (`/api/internal/maintenance`).
* **Database:** MySQL-compatible TiDB Cloud with `DB_SSL=true` and `SESSION_STORE=mysql`.
* **Storage:** Private Cloudflare R2 bucket (`FILE_STORAGE=r2`) serving authorized downloads via short-lived signed URLs.

---
