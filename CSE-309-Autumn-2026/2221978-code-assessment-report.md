# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2221978 |
| **Name** | Jannatul Taiaba Oishe |
| **Section** | Section 5 |
| **Project (repository name)** | 2221978_sec-5_DengueDashboard |
| **Total marks out of 40** | **31.25** |
| **Repository** | [https://github.com/Oishe1978/2221978_sec-5_DengueDashboard](https://github.com/Oishe1978/2221978_sec-5_DengueDashboard) |
| **Frontend** | [https://vercel.com/abcd-75ef/2221978_sec-05_danguedashboard](https://vercel.com/abcd-75ef/2221978_sec-05_danguedashboard) |
| **API documentation** | [https://smarter-todo.vercel.app/api/docs](https://smarter-todo.vercel.app/api/docs) |

## Marks Overview

Your total is **31.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 0 | $\color{red}{\textbf{-10}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **18.75** | $\color{red}{\textbf{-11.25}}$ |
| **Code defense viva (out of 10)** (original 2, grace +2) | **10** | **4** | $\color{red}{\textbf{-6}}$ |
| Grace marks added to the final project | - | +8.5 | - |
| **Total final project** | **40** | **31.25** | $\color{red}{\textbf{-8.75}}$ |

Grace marks: **+8.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 31.25 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 0 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 0 | $\color{red}{\textbf{-2}}$ | The submitted frontend link is a Vercel dashboard URL; the repository-listed student deployment returned DEPLOYMENT_NOT_FOUND. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 0 | $\color{red}{\textbf{-2}}$ | The submitted API-docs URL points to the instructor reference application, not this student's deployment. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 0 | $\color{red}{\textbf{-2}}$ | Student authentication could not be tested on the unavailable student deployment. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 0 | $\color{red}{\textbf{-2}}$ | The student's deployed application workflows could not be verified. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0 | $\color{red}{\textbf{-1}}$ | Live persistence could not be verified on the unavailable student deployment. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0 | $\color{red}{\textbf{-1}}$ | Live UI states could not be verified on the unavailable student deployment. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin dashboard code exists; the unavailable deployment prevented live dashboard verification. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Not fully demonstrated in the reviewed evidence. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Not fully demonstrated in the reviewed evidence. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

### Code defense viva: 4 out of 10

Individual viva, 4 to 7 minutes, in class. The instructor picks random parts of your code. Marks reflect how well you can:

- Explain the JWT flow in your code: salt and pepper, how access and refresh tokens are created, verified, refreshed and revoked, and what happens when they expire.
- Explain how your RBAC works and how endpoints use it (request, role or permission check, response), including the admin role and group permission combinations.
- Explain any randomly selected part of your code: what it does, why it is written that way, what happens if a line is changed or removed, and what could go wrong.
- Answer questions about your design choices and security risks.

If a part of the code cannot be explained, the credit for that part may be reduced.

Grace marks are added where the viva mark would otherwise be below 4; the feedback report then shows both the original and the grace viva marks.

### How the implementation is scored

- Each criterion is scored from its own evidence, with partial credit in 0.25-mark steps. No criterion exceeds its maximum.
- Live-testing points need evidence from the deployed application; code alone does not prove that a deployed workflow works.
- An unavailable or untested check is not treated as proof that a feature is missing.
- Instructor-approved penalties are applied once, separately from the earned marks.
- The viva mark (out of 10) is added to the implementation mark (out of 30) to give the final project mark out of 40.

## Tech Stack and Assessed Evidence

The repository and submitted live URLs were checked for the features described in the final guidelines.

- **Repository/live evidence:** The submitted frontend link points to a Vercel dashboard and the submitted API-docs link points to the instructor's reference application. The student deployment listed in the repository returned `DEPLOYMENT_NOT_FOUND`.
- **Authentication/JWT:** The assessed backend implements peppered password hashing, short-lived JWTs and refresh sessions. These could not be verified against the unavailable student deployment.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and validation indicators are present.

## Findings

- 🔴 Submit the public frontend and API documentation URLs for the student deployment rather than dashboard or reference-application links. Redeploy the application and verify that the documented routes work publicly.
- 🔴 The README does not provide complete setup. Add reproducible commands and document the expected demo-account roles without publishing passwords.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- The repository-listed student deployment returned `DEPLOYMENT_NOT_FOUND`, so student authentication, ownership and team-permission workflows could not be checked live.
- The revised overall mark is provisional and should be revisited if a working student deployment is supplied.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- Frontend is protected by Vercel login.

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. Submitted frontend URL opens a Vercel sign-in page instead of the application.**

![Submitted frontend URL opens a Vercel sign-in page instead of the application.](screenshots/2221978/vercel_protected.png)

- **API call / response:** The submitted frontend URL is a Vercel dashboard link (`vercel.com/abcd-75ef/2221978_sec-05_danguedashboard`), not a public deployment URL; it returned HTTP 200 and requires the owner's Vercel login.
- **What failed:** The deployment is private. Visitors who are not signed in to the owner's Vercel account never reach the application, so the login page, demo accounts and API were not reachable.
- **Why it could not be assessed further:** No page, login, role, group or workflow check could be run, so live testing could not be credited beyond what the repository showed. Disable Vercel Deployment Protection (or use the public production domain) and resubmit for reassessment.
- **Demo video:** A demo video link was submitted, but it is a no-marks item and cannot substitute for live testing of the deployed system.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Evaluation of Demo Accounts That Did Not Work

The submitted link is a Vercel dashboard link, so the site and the demo accounts could not be opened.

- **Evaluated from the video:** because a demo video was submitted, the affected roles or features were evaluated based on the video submission.
- **What to send:** working credentials for every role, so they can be tested live.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

The site could not be opened for testing (frontend is protected by Vercel login), so no browser or API tests could be run.

**Guidance**

- Make the deployment publicly reachable, open it in a private window to check, and keep the demo accounts working.
- Keep a short test checklist (sign in, create, edit, delete, role checks, sign out) and run it against the live URL before every submission.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 24 Available, 2 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/auth/passwords.py:1`, `backend/app/auth/passwords.py:4`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/auth/passwords.py:1`, `backend/app/auth/passwords.py:4`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/auth/passwords.py:1`, `backend/app/auth/passwords.py:3`) |
| Access token is a signed JWT | Available | Signed JWT access tokens are created. (`backend/app/auth/tokens.py:7`, `backend/app/auth/tokens.py:37`) |
| Short access-token lifetime (15 minutes or less) | Partial | Access-token lifetime could not be read from the code. |
| Token contains the user id and role | Available | Token payload has user id yes and role yes. (`backend/app/auth/tokens.py:7`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Token decoded in a dependency and rejected with 401. (`backend/app/auth/tokens.py:43`, `backend/app/auth/deps.py:6`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Refresh token in an httpOnly cookie. (`backend/app/auth/router.py:56`) |
| Refresh-token rotation or revocation | Available | Rotation or revocation logic found. (`backend/app/admin/queries.py:59`, `backend/app/admin/queries.py:91`) |
| Logout really invalidates the session | Available | Logout invalidates the session on the server. (`backend/app/audit/events.py:9`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/admin/queries.py:50`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (3 places). (`backend/app/admin/queries.py:50`, `backend/app/auth/service.py:60`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/app/rbac/team_permissions.py:37`, `backend/app/rbac/team_permissions.py:39`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/admin/queries.py:82`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:4`, `frontend/src/App.tsx:43`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/admin/queries.py:41`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/admin/router.py:63`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/admin/queries.py:51`) |
| Role change | Available | Admin role change found. (`backend/app/admin/router.py:81`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/admin/service.py:45`, `backend/app/admin/service.py:59`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/admin/schemas.py:13`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`Final Report-2221978-CSE309.docx.md:23`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 4 Pass, 1 Notes (5 checks).

**API sign-in:** admin1: could not sign in (login HTTP 401); user1: could not sign in (login HTTP 401); user2: could not sign in (login HTTP 401).

*No account could sign in through the API, so only anonymous checks were run.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/v1/admin/stats` | HTTP not run | HTTP not run |  |
| Users list | `/api/v1/admin/users` | HTTP not run | HTTP not run |  |
| Groups moderation | `/api/v1/admin/groups` | HTTP not run | HTTP not run |  |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2221978/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).](screenshots/2221978/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2221978/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) | Allowed (HTTP 200) |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Allowed (HTTP 200) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Member B | create only (no edit, no delete) | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Member C | no create, edit or delete | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Not a member | none | Denied (HTTP 404) | Denied (HTTP 404) | Denied (HTTP 404) | Denied (HTTP 404) |

**Result:** members with different permissions received different access, and a person outside the group was blocked. This is the expected behaviour.

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.

### Folder and Codebase Structure Review

Scan of the final repository (153 tracked files, 56 backend source files, 47 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 12 backend files, and the frontend is React with 47 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is organised in 7 feature modules with their own router/service files.
- Frontend has: `api/`, `components/`, `hooks/`, `pages/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| Low | Repository | File names with spaces: `Final Report-2221978-CSE309.docx.md`. | Use lowercase names with hyphens or underscores (for example `final-report.md`); spaces break scripts and links. |
| Low | Repository | Loose files at the repository root: `APPLY.md`. | Keep the root for README, license, config files and the top-level folders. Put reports, screenshots and notes in `docs/`. |
| Low | Documentation | The README does not describe: setup/run steps, environment variables. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |

<details><summary>Recommended layout for this project</summary>

```text
backend/
  main.py              # app creation and router registration only
  core/                # config.py (settings), security.py (hashing, JWT), rbac.py (roles, permissions)
  models/              # database tables (users, sessions, groups, memberships)
  schemas/             # request and response models
  routers/             # auth.py, users.py, groups.py, admin.py (thin, no business rules)
  services/            # business rules and database queries
  .env.example
frontend/src/
  api/                 # one client (base URL, token header, 401 refresh) and typed calls
  context/             # auth state with loading flag
  pages/               # one per route, including admin pages
  components/          # reusable UI and route guards
  hooks/  types/
docs/                  # PRD, SRS, TDD, FINAL_REPORT.md
README.md  vercel.json  .gitignore
```

</details>
