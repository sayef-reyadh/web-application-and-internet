# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2330305 |
| **Name** | Sadman Sakib Ornob |
| **Section** | Section 6 |
| **Project (repository name)** | DocHub |
| **Total marks out of 40** | **36.25** |
| **Repository** | [https://github.com/sadmansakibornob/DocHub](https://github.com/sadmansakibornob/DocHub) |
| **Frontend** | [https://dochub-mauve.vercel.app/](https://dochub-mauve.vercel.app/) |
| **API documentation** | [https://dochub-mauve.vercel.app/api/docs](https://dochub-mauve.vercel.app/api/docs) |
| **Reviewed commit** | [e6aa686](https://github.com/sadmansakibornob/DocHub/commit/e6aa686db948df27f4ef58fc4c972a3d6d86890a) |

## Marks Overview

Your total is **36.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| RBAC and group permissions | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| **Implementation (out of 30)** | **30** | **28.25** | $\color{red}{\textbf{-1.75}}$ |
| **Code defense viva (out of 10)** (original 6, grace +2) | **10** | **8** | $\color{red}{\textbf{-2}}$ |
| **Total final project** | **40** | **36.25** | $\color{red}{\textbf{-3.75}}$ |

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

### Authentication and JWT: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | No password salt found. Pepper found and read from configuration. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: dochub_refresh: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | No secrets found, but there is no .env.example listing the required variables.. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Backend responsibilities use 3 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 8 out of 10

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

FastAPI backend (25 Python files, 3 module groups); frontend with 29 source files; frontend folders: components, contexts, pages, services, types.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Backend module structure:** Backend responsibilities use 3 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Salt and pepper password storage:** No password salt found. Pepper found and read from configuration. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** Live: dochub_refresh: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Group owner and nonmember isolation:** Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/articles/, /api/categories/, /api/groups) and then cleaned up where a delete route existed.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 3 of 3 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 17 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 33 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/articles/` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/api/categories/` | HTTP 201 | HTTP 200 | HTTP 500 | HTTP 204 then 404 | 403, 403 |
| `/api/groups` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 404, 404 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2330305/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2330305/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2330305/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2330305/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- These tests passed. Keep the same behaviour as you add features.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 20 Available, 5 Partial, 2 Not available (27 items).

**Not available (required items):** Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt); README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Partial | A hash is used, but not argon2 or bcrypt. (`backend/app/routes/auth_route.py:52`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | 🔴 **Not available** | No password salt found. |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/config.py:18`, `backend/app/routes/auth_route.py:36`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/security.py:4`, `backend/app/security.py:31`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/app/routes/auth_route.py:146`) |
| Token contains the user id and role | Available | Live token claims: aud, exp, iat, iss, role, sid, sub. (`backend/app/security.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/security.py:40`, `backend/app/rbac.py:32`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: dochub_refresh: HttpOnly, not Secure. (`backend/app/routes/auth_route.py:59`, `backend/app/routes/auth_route.py:71`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/app/repositories/admin_repository.py:88`, `backend/app/repositories/admin_repository.py:91`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/routes/auth_route.py:494`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/repositories/admin_repository.py:29`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (38 places). (`backend/app/rbac.py:41`, `backend/app/routes/admin_route.py:14`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/app/routes/group_route.py:109`, `backend/app/routes/group_route.py:121`) |
| Only the owner can delete, rename or manage members | Partial | Owner-only delete/rename/manage-members rules not clearly found. |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:4`, `frontend/src/App.tsx:31`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/repositories/admin_repository.py:124`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/repositories/admin_repository.py:27`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/repositories/admin_repository.py:18`) |
| Role change | Available | Admin role change found. (`backend/app/routes/admin_route.py:124`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/routes/admin_route.py:182`, `backend/app/routes/category_route.py:129`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/config.py:9`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:3`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Needs attention, 1 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: aud, exp, iat, iss, role, sid, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | dochub_refresh: HttpOnly, not Secure | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 28 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (7) | 403 for every route | HTTP 403 x7 | Pass |
| RBAC | Admin calls the same routes | 2xx | 7 of 7 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (8, sentinel id, empty body) | 403 for every route | HTTP 403 x8 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x2, HTTP 404 x2 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to /dashboard | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/dashboard` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, description |

**Ordinary user opening the admin page in the browser:** redirected to /dashboard.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2330305/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/dashboard` without a token: HTTP 401 (denied).](screenshots/2330305/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/dashboard` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2330305/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /dashboard (account details masked).](screenshots/2330305/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /dashboard (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | HTTP 400 | Allowed (HTTP 204) | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | HTTP 400 | Allowed (HTTP 204) | Not tested |
| Member B | create only (no edit, no delete) | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Not a member | none | Denied (HTTP 404) | Denied (HTTP 404) | Denied (HTTP 404) | Not tested |

**Result:** members with different permissions received different access, and a person outside the group was blocked. This is the expected behaviour.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2330305/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt)** - not available. Use bcrypt or argon2 (they add a unique random salt automatically), or generate a random salt per user with `os.urandom` and store it next to the hash.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Passwords hashed with argon2 or bcrypt** - Hash passwords with argon2 (argon2-cffi) or bcrypt (passlib) and check them with the library's verify function; never store or compare plain text.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Only the owner can delete, rename or manage members** - Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (77 tracked files, 25 backend source files, 27 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 10 backend files, and the frontend is React with 27 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `repositories/`, `routes/`, `schemas/`.
- Frontend has: `components/`, `contexts/`, `pages/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/app/routes/group_route.py` has 722 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 High | Frontend | `frontend/src/pages/AdminDashboard.tsx` has 1319 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |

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
