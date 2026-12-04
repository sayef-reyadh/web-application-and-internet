# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2311971 |
| **Name** | Syeda Karima Kashmin |
| **Section** | Section 6 |
| **Project (repository name)** | 2311971-Quiz-Game |
| **Total marks out of 40** | **38** |
| **Repository** | [https://github.com/karima0108/2311971-Quiz-Game](https://github.com/karima0108/2311971-Quiz-Game) |
| **Frontend** | [https://2311971-quiz-game.vercel.app/](https://2311971-quiz-game.vercel.app/) |
| **API documentation** | [https://2311971-quiz-game.vercel.app/api/docs](https://2311971-quiz-game.vercel.app/api/docs) |

## Marks Overview

Your total is **38 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| RBAC and group permissions | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| Security and admin | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| Code quality and organization | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| **Implementation (out of 30)** | **30** | **28** | $\color{red}{\textbf{-2}}$ |
| **Code defense viva (out of 10)** (original 9, grace +1) | **10** | **10** | - |
| **Total final project** | **40** | **38** | $\color{red}{\textbf{-2}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend state handling exists; live coverage of loading, empty and error states is incomplete. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 1 | $\color{red}{\textbf{-1}}$ | Member permissions or roles (member, owner) are defined, but enforcement in the routes was found only once. The frontend shows the member permissions. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.5 | - | Marks carried over from the earlier assessment. |

### Security and admin: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin dashboard routes and UI exist; complete live filtering and detail workflows were not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Not fully demonstrated in the reviewed evidence. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Not fully demonstrated in the reviewed evidence. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

### Code defense viva: 10 out of 10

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

- **Repository/live evidence:** The submitted frontend URL responded.; The submitted API/docs URL responded.
- **Authentication/JWT:** The assessed backend implements peppered password hashing, short-lived JWTs and refresh sessions. All five submitted accounts logged in during the API check.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and validation indicators are present.

## Findings

- 🔴 Complete quiz and group-write workflows, cross-user ownership mutations and live session revocation remain unverified. Exercise them with distinct demo accounts.
- 🔴 The README provides some setup information, but complete run instructions would make the project easier to reproduce and review.
- 🔴 **Refresh tokens:** Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Group access types (create, edit, delete combinations):** Member permissions or roles (member, owner) are defined, but enforcement in the routes was found only once. The frontend shows the member permissions. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- Both submitted admin accounts reached the selected admin endpoint; all three submitted user accounts were denied.
- The revised overall mark is provisional while the remaining live workflows are checked.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/groups, /api/quizzes) and then cleaned up where a delete route existed.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 14 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/quizzes` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |
| `/api/groups` | HTTP 201 | not run | HTTP 200 | HTTP 204 | 403, 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2311971/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2311971/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2311971/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 22 Available, 4 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/security.py:7`, `backend/security.py:43`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/security.py:7`, `backend/security.py:43`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/security.py:11`, `backend/security.py:13`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/jwt_handler.py:4`, `backend/jwt_handler.py:22`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth_config.py:13`) |
| Token contains the user id and role | Available | Live token claims: email, exp, role, sid, sub, user_id. (`backend/jwt_handler.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/jwt_handler.py:30`, `backend/dependencies.py:6`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh_token: HttpOnly, not Secure. (`backend/routers/auth.py:86`, `backend/routers/auth.py:364`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/dependencies.py:43`, `backend/dependencies.py:95`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/routers/auth.py:495`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/create_admin.py:26`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (40 places). (`backend/dependencies.py:65`, `backend/dependencies.py:68`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Partial | Member permissions or roles (member, owner) are defined, but enforcement in the routes was found only once. The frontend shows the member permissions. (`backend/routers/admin_dashboard.py:32`, `backend/routers/groups.py:13`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/routers/groups.py:141`) |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:99`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin_dashboard.py:16`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin_users.py:16`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routers/admin_dashboard.py:35`) |
| Role change | Available | Admin role change found. (`backend/routers/admin_users.py:172`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/routers/admin.py:85`, `backend/routers/admin.py:107`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/routers/admin.py:21`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/database.py:18`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 21 Pass, 1 Needs attention (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: email, exp, role, sid, sub, user_id | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, not Secure | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 9 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (5) | 403 for every route | HTTP 403 x5 | Pass |
| RBAC | Admin calls the same routes | 2xx | 5 of 5 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (12, sentinel id, empty body) | 403 for every route | HTTP 403 x12 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (1 routes) | 403 or 404 | HTTP 403 x2 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Protected page after signing out | login page | login required | Pass |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/dashboard/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: description |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2311971/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admins` without a token: HTTP 401 (denied).](screenshots/2311971/rbac_denied_api.png)

*Browser request to the protected API route `/api/admins` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2311971/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2311971/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group item route that the members could act on was found. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `click:Group Management`, `click:My Groups`, `click:User Management`.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** 50 routes were called with each signed-in account (published schema). **43** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `POST /api/quizzes` | user1, user2, user3 | admin1, admin2 |
| `PATCH /api/quizzes/{quiz_id}` | user1, user2, user3 | admin1, admin2 |
| `DELETE /api/quizzes/{quiz_id}` | user1, user2, user3 | admin1, admin2 |
| `GET /api/quizzes/{quiz_id}/management` | user1, user2, user3 | admin1, admin2 |
| `POST /api/quizzes/{quiz_id}/questions` | user1, user2, user3 | admin1, admin2 |
| `GET /api/questions/{question_id}` | user1, user2, user3 | admin1, admin2 |

- **Group permissions:** not testable live (no group item route that the members could act on was found).
- **Code review:** roles in code: admin, user, demo_admin, demo_user; role-based checks found in 41 place(s).

![admin1 view of /](screenshots/2311971/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2311971/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2311971/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.

### Folder and Codebase Structure Review

Scan of the final repository (77 tracked files, 21 backend source files, 20 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 13 backend files, and the frontend is React with 20 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`, `services/`.
- Frontend has: `components/`, `context/`, `services/`, `types/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/routers/groups.py` has 816 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | `frontend/src/components/UserManagement.tsx` has 799 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| Low | Documentation | The README does not describe: environment variables. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |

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
