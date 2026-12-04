# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2321648 |
| **Name** | Tanvir Mahmud |
| **Section** | Section 5 |
| **Project (repository name)** | gym-buddy |
| **Total marks out of 40** | **39.25** |
| **Repository** | [https://github.com/TanvirMahmudTushar/gym-buddy](https://github.com/TanvirMahmudTushar/gym-buddy) |
| **Frontend** | [https://2321648gymbuddy.vercel.app/](https://2321648gymbuddy.vercel.app/) |
| **API documentation** | [https://2321648gymbuddy.vercel.app/api/docs](https://2321648gymbuddy.vercel.app/api/docs) |
| **Reviewed commit** | [a98364d](https://github.com/TanvirMahmudTushar/gym-buddy/commit/a98364dcf67b8d8c1ec0ad182a0eb004f0980206) |

## Marks Overview

Your total is **39.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| **Implementation (out of 30)** | **30** | **29.25** | $\color{red}{\textbf{-0.75}}$ |
| **Code defense viva (out of 10)** (original 10, already at the maximum) | **10** | **10** | - |
| **Total final project** | **40** | **39.25** | $\color{red}{\textbf{-0.75}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The assessed code has a very large backend module (1647 lines). Keep modules small enough to review. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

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

FastAPI backend (53 Python files, 4 module groups); frontend with 141 source files; frontend folders: components, context, hooks, layouts, pages, services, types, utils.

Strong areas in the reviewed evidence: api documentation and live api contract, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 2 of 5 submitted accounts logged in; no comparable admin-versus-user check was recorded. Make every submitted demo account log in on the deployed system.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Maintainability:** The assessed code has a very large backend module (1647 lines). Keep modules small enough to review.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Show loading, empty, error and unauthorized states for every network-dependent screen.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 2 logged in; 2 admin account(s) reached the admin check and 0 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/v1/announcements, /api/v1/classes, /api/v1/groups) and then cleaned up where a delete route existed.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 3 of 6 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 36 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 10 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/v1/members` | HTTP 422 | not run | not run | no delete route | not tested |
| `/api/v1/classes` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/api/v1/plans` | HTTP 409 | not run | not run | no delete route | not tested |
| `/api/v1/announcements` | HTTP 201 | not run | HTTP 200 | HTTP 204 | 403, 403 |
| `/api/v1/workouts` | HTTP 404 | not run | not run | no delete route | not tested |
| `/api/v1/groups` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 404, 404 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2321648/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2321648/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2321648/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2321648/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- After sign-out, clear the stored token and redirect protected pages to the login page.
- `/api/v1/members` rejected generic test data (HTTP 422). Document the required fields in the API docs and make optional fields truly optional.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 24 Available, 3 Partial, 0 Not available (27 items).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/security.py:1`, `backend/app/security.py:12`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/security.py:1`, `backend/app/security.py:12`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/security.py:1`, `backend/app/security.py:2`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/security.py:11`, `backend/app/security.py:120`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 5 minutes. (`backend/app/security.py:20`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, role, sid, sub. (`backend/app/security.py:11`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/security.py:128`, `backend/app/deps.py:5`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`backend/app/routers/auth.py:30`, `backend/app/routers/auth.py:36`) |
| Refresh-token rotation or revocation | Partial | Live: the old refresh token still worked after use (no rotation). (`backend/app/database.py:46`, `backend/app/deps.py:51`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/models.py:990`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/models.py:96`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (4 places). (`backend/app/rbac.py:124`, `backend/app/rbac.py:137`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (assign, create, edit) are defined and enforced in 53 place(s). The frontend shows the member permissions. (`backend/app/rbac.py:4`, `backend/app/rbac.py:10`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/models.py:1319`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:29`, `frontend/src/components/UserActionModal.tsx:184`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/routers/admin.py:45`) |
| Users list with search, filters and pagination | Partial | Users list found; has search, pagination; missing role filter, status filter. Live API route: `GET /api/v1/admin/users`. (`backend/app/routers/admin.py:57`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/routers/admin.py:1`) |
| Role change | Available | Admin role change found. (`backend/app/routers/admin.py:37`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/errors.py:47`, `backend/app/models.py:280`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/models.py:8`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/app/errors.py:155`) |
| No secrets in the repository (only .env.example) | Partial | A default secret is hard-coded as a fallback (backend/app/security.py:25). The app should refuse to start without a real secret from the environment. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:3`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Fail, 1 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 5.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, role, sid, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 15 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 200 | 🔴 **Fail** |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (7) | 403 for every route | HTTP 403 x7 | Pass |
| RBAC | Admin calls the same routes | 2xx | 7 of 7 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (10, sentinel id, empty body) | 403 for every route | HTTP 403 x10 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to / | Pass |
| Browser | Protected page after signing out | login page | still shown for admin1, admin2, user1, user2, user3 | Needs attention |

**What these results mean**

- **Old refresh token replayed after use:** The old refresh token still works, so a stolen token could be reused (no rotation).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/v1/admin/stats` | HTTP 200 | HTTP 403 | application/json; fields: equipment |
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/v1/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, owner_email |

**Ordinary user opening the admin page in the browser:** redirected to /.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2321648/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).](screenshots/2321648/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2321648/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).](screenshots/2321648/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: the owner could not create a group (HTTP 403). The repository scan above is the only evidence for group permission combinations.

### Role Access Test (Live)

The app has several roles, so one labelled test user was created for each role (they stay in your database and can be deleted) and every role tried to create, edit and delete a record on the main resources.

**`/api/v1/announcements`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |
| user | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| trainer | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| gym_manager | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |

**`/api/v1/equipment`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |
| user | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| trainer | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| gym_manager | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |

**Result:** roles received different access.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2321648/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Old refresh token replayed after use:** HTTP 200. The old refresh token still works, so a stolen token could be reused (no rotation).

**Partly done or weak**

- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (259 tracked files, 52 backend source files, 140 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 25 backend files, and the frontend is React with 140 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`, `services/`.
- Frontend has: `components/`, `context/`, `hooks/`, `layouts/`, `pages/`, `services/`, `types/`, `utils/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/app/models.py` has 1648 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |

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
