<html><head></head><body><h1>CareerConnect — Project Wiki</h1>
<h2>1. Project Overview</h2>
<p><strong>CareerConnect</strong> is a full-stack job search and application tracking platform built for <strong>SOEN 341</strong>. It connects <strong>Job Seekers</strong> and <strong>Employers</strong> with role-based dashboards, resume management, AI-powered resume feedback and job matching, and real-time notifications.</p>
<h3>Tech Stack</h3>
<ul>
<li><strong>Backend:</strong> Node.js (22.x), Express 5, <code>express-session</code> (<code>memory</code> locally / <code>express-mysql-session</code> in production), <code>multer</code>, <code>bcrypt</code></li>
<li><strong>Frontend:</strong> Vanilla HTML5, CSS3, JavaScript, Bootstrap Icons</li>
<li><strong>Database:</strong> MySQL 8.0+ (local) / TiDB Cloud Starter (hosted)</li>
<li><strong>File Storage:</strong> Local private directories (development) / Cloudflare R2 private bucket (hosted)</li>
<li><strong>AI Integration:</strong> Google Gemini API (<code>gemini-flash-lite-latest</code>)</li>
<li><strong>Testing &amp; CI:</strong> Jest, Supertest, Node.js built-in test runner (<code>node --test</code>), GitHub Actions</li>
</ul>
<hr>
<h2>2. System Architecture</h2>
<pre><code class="language-mermaid">flowchart LR
    Browser["Browser (HTML / CSS / Vanilla JS)"] --&gt; Express["Express 5 Server (server.js / index.js)"]
    Express --&gt; Auth["Session &amp; Auth (express-session)"]
    Express --&gt; Routes["API Routes (feedback, job-matching, resumes, cloud-profile)"]
    Express --&gt; DB[("MySQL / TiDB Cloud")]
    Routes --&gt; DB
    Routes --&gt; Gemini["Google Gemini API"]
    Routes --&gt; R2["Cloudflare R2 / Local Private Storage"]
    Express --&gt; External["External Job Boards (Remotive &amp; Arbeitnow)"]
</code></pre>
<h3>Layers</h3>
<ul>
<li><strong>Frontend (<code>public/</code>):</strong> Static HTML/CSS/JS pages served by Express (or Vercel CDN) communicating with the backend via <code>fetch</code> (<code>/api/*</code>).</li>
<li><strong>Backend (<code>server/</code>):</strong> Express 5 server handling authentication, role-based access control (<code>job_seeker</code> / <code>employer</code>), job/application workflows, notifications, and background deadline archiving.</li>
<li><strong>AI Services (<code>server/ai/</code>, <code>server/routes/</code>):</strong> Shared resume reader (PDF, DOC, DOCX) and Gemini client with schema validation, rate limiting, and timeouts for Resume Feedback, CV Match Scoring, and Job Matching.</li>
<li><strong>Data &amp; Storage:</strong> MySQL 8+ / TiDB for relational data and sessions, paired with local private directories (dev) or private Cloudflare R2 buckets (production) for resumes and avatars.</li>
</ul>
<h3>Repository Structure</h3>
<pre><code class="language-text">/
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
</code></pre>
<hr>
<h2>3. Local Setup &amp; Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li><strong>Node.js 22+</strong> (<code>node -v</code>)</li>
<li><strong>MySQL 8.0+</strong> running locally</li>
</ul>
<h3>Steps</h3>
<ol>
<li><strong>Install dependencies:</strong>
<pre><code class="language-bash">cd new_code
npm install
</code></pre>
</li>
<li><strong>Configure environment variables:</strong>
Copy <code>new_code/.env.example</code> to <code>new_code/.env</code> and fill in your local credentials:
<ul>
<li><code>DB_HOST=localhost</code>, <code>DB_PORT=3306</code>, <code>DB_USER=root</code>, <code>DB_PASSWORD=...</code>, <code>DB_NAME=recruiting_website</code></li>
<li><code>GEMINI_API_KEY=...</code> <em>(required for AI Resume Feedback &amp; AI Job Matching)</em></li>
<li><code>GEMINI_MODEL=gemini-flash-lite-latest</code> <em>(optional)</em></li>
</ul>
</li>
<li><strong>Initialize the database:</strong>
For a brand-new database, import <code>new_code/database.sql</code> once, then run all numbered migrations in order (<code>001</code> through <code>007</code>). For an existing database, run only pending migrations:
<pre><code class="language-sql">SOURCE new_code/migrations/001_add_applications_and_resume_path.sql;
SOURCE new_code/migrations/002_link_submitted_application_resumes.sql;
SOURCE new_code/migrations/003_archive_job_postings.sql;
SOURCE new_code/migrations/004_create_notifications.sql;
SOURCE new_code/migrations/004_optional_posting_deadlines.sql;
SOURCE new_code/migrations/005_job_seeker_match_profile.sql;
SOURCE new_code/migrations/006_deprecate_deadline.sql;
SOURCE new_code/migrations/007_add_resume_owner.sql;
</code></pre>
<em>(Optional: run <code>SOURCE new_code/deployment/sessions.sql;</code> if testing <code>SESSION_STORE=mysql</code>.)</em></li>
<li><strong>Verify schema &amp; start the server:</strong>
<pre><code class="language-bash">npm run check:database
npm start
</code></pre>
Open <code>http://localhost:3000</code>.</li>
</ol>
<hr>
<h2>4. Features &amp; User Flows</h2>
<h3>Job Seekers</h3>
<ul>
<li><strong>Profile &amp; Skills:</strong> Edit personal/contact info (with phone/postal formatting and optional city geolocation), upload profile picture, manage flexible custom skill tags + quick suggestions, and upload/preview/remove a resume (PDF, DOC, DOCX) or build one in the <strong>Resume Builder</strong>.</li>
<li><strong>Job Discovery &amp; Online Jobs:</strong> Search and filter open postings (Location, Employment Type including Hybrid, Category, Company, Date Posted), and optionally load live remote postings from <strong>Remotive</strong> and <strong>Arbeitnow</strong>.</li>
<li><strong>CV Match Scoring:</strong> Click <strong>"Score jobs against my CV"</strong> on the Jobs page to score open postings (<code>0–100</code>) against your uploaded resume and sort by <strong>Best match</strong>.</li>
<li><strong>AI Resume Feedback:</strong>
<ul>
<li><strong>General feedback</strong> on your Profile page (overall score, strengths, suggested edits, ATS tips).</li>
<li><strong>Job-specific feedback</strong> on any Job Detail page before applying (includes job match score and gaps vs. the posting).</li>
</ul>
</li>
<li><strong>AI Job Matching:</strong> Get tailored job recommendations based on skills, education, experience, preferences, and resume.</li>
<li><strong>Applications &amp; Notifications:</strong> Apply with your profile resume or upload a new resume, track application statuses (<code>Applied</code>, <code>Under Review</code>, <code>Interview</code>, <code>Offered</code>, <code>Rejected</code>), view analytics, and receive notifications.</li>
</ul>
<h3>Employers</h3>
<ul>
<li><strong>Company Profile &amp; Dashboard:</strong> Manage company details and view posting/applicant summaries.</li>
<li><strong>Job Management:</strong> Create, edit, and archive job postings, with optional application deadlines (auto-archived when expired).</li>
<li><strong>Applicant Review:</strong> Filter applicants by job posting and status, view submitted application details, download private submitted resumes, and update application statuses.</li>
</ul>
<hr>
<h2>5. Database Schema Overview</h2>
<ul>
<li><code>users</code> — Accounts (<code>id</code>, <code>email</code>, <code>password</code>, <code>role</code>)</li>
<li><code>job_seeker_profiles</code> &amp; <code>employer_profiles</code> — Role-specific profile info and file references</li>
<li><code>job_seeker_skills</code> — Custom skills per job seeker</li>
<li><code>job_seeker_match_profile</code> — Education, experience, and job-search preferences for AI matching</li>
<li><code>jobs</code> — Job postings (<code>archived_at</code>, <code>deadline_at</code>)</li>
<li><code>applications</code> — Submitted applications, status, cover notes, and private submitted resume snapshots</li>
<li><code>notifications</code> — User notifications (<code>new_application</code>, <code>status_update</code>, <code>interview_invite</code>, <code>job_offer</code>, <code>deadline_reminder</code>)</li>
<li><code>resumes</code> — Saved Resume Builder documents scoped by <code>user_id</code></li>
<li><code>sessions</code> — MySQL session store table (used in production when <code>SESSION_STORE=mysql</code>)</li>
</ul>
<hr>
<h2>6. Development Workflow</h2>
<blockquote>
<p>Fill in the bracketed items with what your team actually did, so the wiki matches the repo you demo.</p>
</blockquote>
<h3>Branching Strategy</h3>
<ul>
<li><code>main</code> — stable, deployable code. [TODO: confirm it is protected / requires PR review]</li>
<li><code>develop</code> — [TODO: integration branch, if used]</li>
<li><code>feature/&lt;short-name&gt;</code> — one branch per user story or task, merged by pull request.</li>
</ul>
<h3>Sprints, Milestones &amp; Project Board</h3>
<ul>
<li>One GitHub <strong>Milestone</strong> per sprint (Sprint 1–4); each issue is assigned to the milestone of the sprint it belongs to.</li>
<li>The <strong>Project Board</strong> has columns: [TODO: To Do / In Progress / Review / Done].</li>
<li>Sprint plans and retrospectives: see <code>Sprint planning.md</code>.</li>
</ul>
<h3>User Stories → Tasks</h3>
<p>Each <strong>user story</strong> issue is broken into <strong>task</strong> issues, linked using "Part of #&lt;story&gt;" or a task list in the story. Pull requests reference their issue with <code>Closes #&lt;n&gt;</code>.</p>
<p><em>Example:</em> [TODO: pick one story, e.g. "As a job seeker, I can get AI feedback on my resume" → its task issues → the PR that closed them]</p>
<h3>Labels</h3>

Label | Used for
-- | --
user story | A feature written from a user's point of view
task | A work item that implements part of a story
bug | Defects found during development or testing
acceptance test | Issues covering acceptance-test work
AI feature | Anything involving Gemini or AI evaluation
priority: high/medium/low | Scheduling urgency


<ul>
<li>Commit counts, lines added/deleted, and activity over time: GitHub <strong>Insights → Contributors</strong>. Merged PRs and closed issues: <strong>Insights → Pulse</strong>.</li>
</ul></body></html>