# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2110508 |
| **Name** | Musficur Rahman Jim |
| **Section** | Section 6 |
| **Project (repository name)** | Campus-Event-Management-System-2110508 |
| **Total marks out of 40** | **31.25** |
| **Repository** | [https://github.com/Jim-007/Campus-Event-Management-System-2110508](https://github.com/Jim-007/Campus-Event-Management-System-2110508) |
| **Frontend** | [https://campus-event-management-system-2110.vercel.app/](https://campus-event-management-system-2110.vercel.app/) |
| **API documentation** | [https://campus-event-management-system-2110.vercel.app/api/docs](https://campus-event-management-system-2110.vercel.app/api/docs) |

## Marks Overview

Your total is **31.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8 | $\color{red}{\textbf{-2}}$ |
| Authentication and JWT | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| **Implementation (out of 30)** | **30** | **26.75** | $\color{red}{\textbf{-3.25}}$ |
| **Code defense viva (out of 10)** (original 2, grace +2) | **10** | **4** | $\color{red}{\textbf{-6}}$ |
| Grace marks added to the final project | - | +0.5 | - |
| **Total final project** | **40** | **31.25** | $\color{red}{\textbf{-8.75}}$ |

Grace marks: **+0.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 31.25 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 8 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1 | $\color{red}{\textbf{-1}}$ | Authenticated group and session lists responded; complete event and group-write workflows were not verified end to end. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend error and loading handling exists; live coverage of all states is incomplete. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin dashboard routes and UI exist; complete live filtering and detail workflows were not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Authentication and RBAC modules and an admin router are separate, while many routes remain in the main file. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The implementation is named and structured consistently, though the main backend module is large. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Not fully demonstrated in the reviewed evidence. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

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

- **Repository/live evidence:** The submitted frontend URL responded.; The submitted API/docs URL responded.
- **Authentication/JWT:** The assessed backend implements peppered bcrypt hashing, short-lived JWTs and refresh sessions. All five submitted accounts logged in during the API check.
- **RBAC/ownership/groups:** A reusable RBAC module implements role, ownership and group-permission checks.
- **Security/admin:** Admin safeguards are present in the assessed source.

## Findings

- 🔴 The backend has development fallback signing-secret and pepper values. Require secure environment-provided values in production rather than relying on the defaults.
- 🔴 The group-owner helper permits system administrators as an exception. Review whether that exception matches the required owner-only group-management policy.
- 🔴 Many backend routes remain in the main application file. Separate event and group routes into focused modules so authorization rules.
- 🔴 **Refresh tokens:** Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- Both submitted admin accounts reached the selected admin endpoint; all three submitted user accounts were denied. Authenticated group and session lists responded.
- The revised overall mark is provisional; event and group-write workflows, cross-user ownership mutations and session revocation remain unverified live.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/events, /api/groups) and then cleaned up where a delete route existed.
- **Issue:** HTTP 5xx during browsing: GET /api/auth/sessions; GET /api/events; GET /api/groups.
- Access token still accepted after logout (admin1, admin2).

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/signup` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was blocked.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2110508/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2110508/signup_dashboard.png)

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 11 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 7 pages, 2 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/groups` | HTTP 201 | not run | HTTP 200 | HTTP 200 | 403, 403 |
| `/api/events` | HTTP 201 | not run | HTTP 200 | HTTP 200 | 403, 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2110508/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2110508/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2110508/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Fix server errors (HTTP 5xx): GET /api/auth/sessions, GET /api/events, GET /api/groups. Catch exceptions and return a clear 4xx message for bad input.
- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 23 Available, 3 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth.py:9`, `backend/auth.py:20`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth.py:9`, `backend/auth.py:20`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/auth.py:15`, `backend/auth.py:24`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth.py:8`, `backend/auth.py:41`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth.py:17`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sub, type. (`backend/auth.py:8`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth.py:46`, `backend/auth.py:28`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh_token: HttpOnly, not Secure. (`backend/main.py:139`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/main.py:241`, `backend/main.py:242`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/main.py:269`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/auth.py:33`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (12 places). (`backend/rbac.py:54`, `backend/routers/admin.py:15`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/main.py:35`, `backend/main.py:397`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/main.py:408`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:4`, `frontend/src/App.tsx:19`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:41`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:67`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routers/admin.py:24`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:245`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/routers/admin.py:170`, `backend/routers/admin.py:172`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/main.py:11`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:61`) |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Partial | A hosted SQL driver is configured. A .db file is also committed (backend/campusconnect.db). (`.env.example:1`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Partial | UI covers: loading, error, responsive. Missing: empty. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 19 Pass, 1 Needs attention, 2 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 14.9 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sub, type | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, not Secure | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 16 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (8, sentinel id, empty body) | 403 for every route | HTTP 403 x8 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x4 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to /dashboard | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP 403 | application/json; fields: total_events |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, description |

**Ordinary user opening the admin page in the browser:** redirected to /dashboard.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2110508/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2110508/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2110508/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /dashboard (account details masked).](screenshots/2110508/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /dashboard (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 200) | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Allowed (HTTP 200) | Denied (HTTP 403) | Not tested |
| Member B | create only (no edit, no delete) | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Not a member | none | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |

**Result:** members with different permissions received different access, and a person outside the group was blocked. This is the expected behaviour.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2110508/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

![Page `/dashboard` opened as the demo user1: the API call GET /api/events returned HTTP 500 (account details masked).](screenshots/2110508/issue_page_1.png)

*Page `/dashboard` opened as the demo user1: the API call GET /api/events returned HTTP 500 (account details masked).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Hosted database (not a SQLite file)** - Use a hosted Postgres database (Neon or Supabase) through `DATABASE_URL`; a SQLite file does not survive Vercel restarts.
- 🔴 **Responsive layout with loading, error and empty states** - Add loading, error and empty states to every page, and responsive layout rules for phone widths.

### Folder and Codebase Structure Review

Scan of the final repository (48 tracked files, 8 backend source files, 7 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 5 backend files, and the frontend is React with 7 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- Frontend has: `components/`, `context/`, `pages/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Repository | Committed database file: `backend/campusconnect.db` and 1 more. | Remove it from Git (`git rm --cached`) and add it to `.gitignore`. Keep only source files and `.env.example` in the repository. |
| 🔴 Medium | Backend | `backend/main.py` has 678 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | Route handlers talk to the database directly (36 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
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
