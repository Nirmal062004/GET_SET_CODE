# Product Requirements Document (PRD)

**Project:** Get-Set-Code

**Purpose:** Define the scope, core functionality, and module decomposition for the Get-Set-Code e-learning website so engineering and product stakeholders have a shared implementation plan.

**Audience:** Product manager, frontend/backend engineers, designer, QA, DevOps.

**Assumptions & Constraints**
- Primary delivery is a responsive web application (desktop + mobile).
- No mandatory paid integrations initially; optional payment gateway for monetization later.
- Static hosting (Netlify/Vercel) and simple backend/API (serverless or Node) are acceptable.
- Current codebase is static HTML/CSS with assets; new modules will integrate with that structure.

**Goals**
- Provide browseable courses and learning paths.
- Allow users to sign up, view profile, enroll in courses, and complete lessons.
- Offer an admin interface for content management and user management.
- Be accessible, performant, and easy to maintain.

**Core Functionality (Features)**
- Onboarding & Authentication:
  - Sign up (email/password), sign in, sign out, password reset.
  - Optional social login (Google) as an enhancement.
- Public Site:
  - Home page, about, contact, courses listing, course detail pages, search & filtering.
  - Static pages: `about.html`, `contact.html`, `courses.html`, landing content.
- Course Consumption:
  - Course structure: sections/lessons, video embedding, text content, resources downloads.
  - Progress tracking per user (lesson complete markers).
- User Profile & Dashboard:
  - Profile editing, enrolled courses list, progress summary.
- Enrollment & Access Control:
  - Enroll/unenroll flows, access control to lessons for enrolled users.
- Admin / Content Management:
  - CRUD for courses, sections, lessons, and resources.
  - User management (view, deactivate), simple analytics (counts).
- Search & Filtering:
  - Search courses by title, tags; category and difficulty filters.
- Notifications & Messaging:
  - Email notifications for sign-up and course enrollment (optional SMTP or third-party).
- Monetization (optional phase):
  - Paid courses or subscriptions via payment gateway (Stripe/PayPal).

**Module Breakdown**
- Frontend Module:
  - Purpose: UI rendering, routing, client-side interactions.
  - Components: Home, CourseList, CourseDetail, Auth (Login/Signup), Profile, Dashboard, Admin UI.
  - Tech: Continue with static HTML/CSS now; plan progressive enhancement with React/Vue in later phase.
- Backend / API Module:
  - Purpose: Authentication, business logic, data APIs.
  - Endpoints: `/api/auth/*`, `/api/users/*`, `/api/courses/*`, `/api/enrollments/*`, `/api/admin/*`.
  - Tech options: Serverless functions (Netlify/AWS Lambda) or Node/Express REST API.
- Database Module:
  - Purpose: Persist users, courses, enrollments, progress, assets metadata.
  - Candidate stores: PostgreSQL (relational) or a managed NoSQL (MongoDB) depending on relations required.
- Auth & Security Module:
  - JWT or session-based auth, password hashing, input validation, rate limiting.
- Content Module (CMS):
  - Purpose: Manage course content; can be simple admin UI backed by the API or an external headless CMS (Strapi, Sanity) in a later phase.
- Media & Assets Module:
  - Purpose: Host images/videos/docs. Use CDN or cloud storage (S3/Netlify Large Media).
- Notifications Module:
  - Purpose: Send transactional emails (sign-up, enrollment). Integrate with SMTP or services like SendGrid.
- Payments Module (optional):
  - Purpose: Handle purchases/subscriptions. Integrate with Stripe or PayPal securely.
- DevOps & Deployment Module:
  - Purpose: CI/CD pipelines (GitHub Actions removed per preference), static hosting, backend hosting, environment configuration.

**APIs & Data Models (high-level)**
- User:
  - id, name, email, password_hash, role (student/admin), created_at
- Course:
  - id, title, description, category, tags, difficulty, author_id, published, created_at
- Section/Lesson:
  - id, course_id, title, content, video_url, order
- Enrollment:
  - id, user_id, course_id, enrolled_at, progress

**Non-Functional Requirements**
- Performance: Page load time <= 2s on 3G simulated mobile for primary pages.
- Accessibility: WCAG AA compliance for core flows (signup, course reading).
- Security: OWASP Top 10 mitigations, password storage with bcrypt/argon2, secure cookies/CSRF protection where applicable.
- Scalability: Design APIs to scale horizontally; use CDN for static assets.

**Acceptance Criteria**
- Public course listing and course detail pages render correctly on desktop and mobile.
- A user can sign up, sign in, enroll in a course, and mark lessons complete.
- Admin can create, update, delete a course and its lessons via the admin UI.
- Basic email notifications are sent for sign-up and enrollment (or a clear stubbed flow exists).

**Milestones & Timeline (example)**
- Week 1: Project setup, scaffolding, auth API, basic UI pages.
- Week 2: Course API, course listing and detail pages, enrollment flow.
- Week 3: User dashboard, progress tracking, admin CRUD for courses.
- Week 4: QA, accessibility checks, deployment to staging, basic analytics.

**Risks & Mitigations**
- Risk: Media hosting costs or large video bandwidth.
  - Mitigation: Use external video hosting (YouTube/Cloudflare Stream) or lazy-load videos.
- Risk: Scope creep (features beyond MVP).
  - Mitigation: Prioritize must-haves for MVP and defer payments/CMS integrations to later phases.

**Open Questions**
- Do we need paid content at launch or only free content?
- Preferred backend technology and hosting constraints?
- Required third-party integrations (analytics, SSO, LMS compatibility)?

**Deliverables**
- `PRD.md` (this document)
- API spec doc (endpoints and request/response shapes) — next step
- Minimal MVP checklist and acceptance tests

---

If you'd like, I can:
- Convert this into a more formal `PRD.md` in the repo (I will save it as `Get-Set-Code/PRD.md`).
- Expand the API spec into endpoint-level definitions.
- Produce a sprint-by-sprint roadmap and ticket list.
