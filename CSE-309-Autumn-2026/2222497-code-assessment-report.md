# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2222497 |
| **Name** | Zarin Tabassum Medha |
| **Section** | Section 5 |
| **Project (repository name)** | 2222497-Zarin-smart-campus-lost-and-found |
| **Total marks out of 40** | **39.25** |
| **Repository** | [https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found](https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found) |
| **Frontend** | [https://campus-lost-found-medha.vercel.app/](https://campus-lost-found-medha.vercel.app/) |
| **API documentation** | [https://campus-lost-found-medha.vercel.app](https://campus-lost-found-medha.vercel.app) |
| **Reviewed commit** | [6729fec](https://github.com/2222497-gif/2222497-Zarin-smart-campus-lost-and-found/commit/6729feca66d68a0f7f071c1e49032fbb8982f346) |

## Marks Overview

Your total is **39.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 7.5 | $\color{red}{\textbf{-2.5}}$ |
| Authentication and JWT | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| RBAC and group permissions | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 3.75 | $\color{red}{\textbf{-1.25}}$ |
| **Implementation (out of 30)** | **30** | **25** | $\color{red}{\textbf{-5}}$ |
| **Code defense viva (out of 10)** (original 4, grace +1.5) | **10** | **5.5** | $\color{red}{\textbf{-4.5}}$ |
| Grace marks added to the final project | - | +8.75 | - |
| **Total final project** | **40** | **39.25** | $\color{red}{\textbf{-0.75}}$ |

Grace marks: **+8.75** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 39.25 out of 40.

Mid-term grace: **+5** marks were added to your mid-term project assessment as grace. This is part of your course total and not of the final project marks above.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 7.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 1.5 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 0.5 | $\color{red}{\textbf{-1.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 1.25 | $\color{red}{\textbf{-0.75}}$ | No server-side admin role check found. A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 3.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Backend responsibilities use 3 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Frontend sources use 0 organizational folders (none). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The assessed code has a very large backend module (1290 lines). Keep modules small enough to review. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 5.5 out of 10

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

FastAPI backend (6 Python files, 3 module groups); frontend with 3 source files.

Strong areas in the reviewed evidence: api documentation and live api contract, refresh, logout and revocation, admin features.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 1 of 5 submitted accounts logged in; no comparable admin-versus-user check was recorded. Make every submitted demo account log in on the deployed system. No marks were deducted for this submission mistake; grace marks were given.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Backend module structure:** Backend responsibilities use 3 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Frontend organization:** Frontend sources use 0 organizational folders (none). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Maintainability:** The assessed code has a very large backend module (1290 lines). Keep modules small enough to review.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Admin role enforced on the server:** No server-side admin role check found. A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Organize frontend code into components, services, types and pages/utilities.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 1 logged in; 1 admin account(s) reached the admin check and 0 ordinary account(s) were denied. Frontend: HTTP 200.
- The submitted admin account logged in and reached the admin statistics endpoint; an altered JWT signature was rejected.
- The remaining submitted login attempts returned HTTP 422, so ordinary-user role and ownership comparisons remain unverified.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 1 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.

### Login Combinations Retried

- **Demo accounts not provided:** the form entries for admin2, user1, user2, user3 were placeholder text (for example "N/A" or "none"), not real accounts. Only 1 of 5 required demo accounts could be tested, so ordinary-user denial, member and nonmember group checks and similar role checks could not be completed. This affects the **Vercel live-testing** part of the implementation mark. Please submit working demo IDs and passwords for every role.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/register` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was blocked.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2222497/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2222497/signup_dashboard.png)

### Evaluation of Demo Accounts That Did Not Work

Only the admin1 account is a real account; the entries for admin2, user1, user2 and user3 are placeholder text.

- **Evaluated from the video:** because a demo video was submitted, the affected roles or features were evaluated based on the video submission.
- **What to send:** working credentials for every role, so they can be tested live.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 1 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| API record tests | Could not run (no reachable OpenAPI schema) | No usable API schema or login. |
| Pages opened after sign-in | 1 pages, 0 with server errors | Pages should load without failed API calls. |
| Sign out | protected page after sign-out: blocked; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2222497/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2222497/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

**Guidance**

- Make every submitted demo ID and password work on the live site, and re-enter any value that was rejected.
- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 17 Available, 7 Partial, 3 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; Admin-only access is checked on the server; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth.py:9`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth.py:9`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth.py:7`, `backend/auth.py:73`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth.py:16`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, jti, role, sid, sub. (`backend/auth.py:7`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth.py:77`, `backend/auth.py:40`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh token returned in the JSON body (stored by JavaScript). (`backend/main.py:370`, `backend/main.py:414`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/auth.py:68`, `backend/auth.py:81`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/main.py:459`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/auth.py:58`) |
| Admin-only access is checked on the server | 🔴 **Not available** | No server-side admin role check found. |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | A role-to-permission matrix is defined and enforced through permission checks in 7 place(s) (roles hold different action combinations). (`backend/main.py:50`, `backend/main.py:56`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/rbac.py:239`) |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:179`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/stats`. Details were not confirmed. |
| Users list with search, filters and pagination | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/users`. Details were not confirmed. |
| Ban and unban with a reason | Partial | Not clearly found in the code scan, but the live API has `PATCH /api/admin/users/{user_id}/ban`. Details were not confirmed. |
| Role change | Partial | Not clearly found in the code scan, but the live API has `PATCH /api/admin/users/{user_id}/role`. Details were not confirmed. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/main.py:1110`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/schemas.py:2`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`FINAL_REPORT.md:102`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Needs attention (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: could not sign in (login HTTP 422).

*user1 tests used a labelled test account registered by the audit, because the submitted demo account did not sign in.*

*The API docs are not reachable, so the route list was rebuilt from the repository source; routes that exist only at runtime are not covered.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, jti, role, sid, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh token delivery | httpOnly cookie or hashed server-side token | refresh token returned in the JSON body (stored by JavaScript) | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 5 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (3) | 403 for every route | HTTP 403 x3 | Pass |
| RBAC | Admin calls the same routes | 2xx | 3 of 3 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (3, sentinel id, empty body) | 403 for every route | HTTP 403 x3 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Refresh token delivery:** A token in JavaScript-readable storage can be stolen by XSS; prefer an httpOnly cookie.

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2222497/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2222497/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

### Group Permission Combination Test (Live)

The live group permission test could not run: the API schema was not reachable, so routes could not be discovered. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 1 of 5 submitted accounts signed in (could not sign in: admin2, user1, user2, user3).
- **Pages that mention groups, teams, members, roles or permissions:** `/`.
- **API:** not run (fewer than two submitted accounts could sign in through the API).
- **Group permissions:** not testable live (the API schema was not reachable, so routes could not be discovered).
- **Code review:** roles in code: owner, member; role-based checks found in 7 place(s).

![admin1 view of /](screenshots/2222497/hand_ui_admin1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2222497/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

![Sign-in with the submitted admin2 credentials was rejected: "Campus Lost & Found Home Browse Items Report Item Login Campus Lost & Found WELCOME TO OUR CAMPUS PLATFORM. Helping students report and find" (account details masked).](screenshots/2222497/issue_login_1.png)

*Sign-in with the submitted admin2 credentials was rejected: "Campus Lost & Found Home Browse Items Report Item Login Campus Lost & Found WELCOME TO OUR CAMPUS PLATFORM. Helping students report and find" (account details masked).*

![Sign-in with the submitted user1 credentials was rejected: "Campus Lost & Found Home Browse Items Report Item Login Campus Lost & Found WELCOME TO OUR CAMPUS PLATFORM. Helping students report and find" (account details masked).](screenshots/2222497/issue_login_2.png)

*Sign-in with the submitted user1 credentials was rejected: "Campus Lost & Found Home Browse Items Report Item Login Campus Lost & Found WELCOME TO OUR CAMPUS PLATFORM. Helping students report and find" (account details masked).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **Admin-only access is checked on the server** - not available. Protect every admin route with one server-side check (for example a `require_admin` dependency) so ordinary users get 403.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Overview statistics** - Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.

### Folder and Codebase Structure Review

Scan of the final repository (43 tracked files, 6 backend source files, 2 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 3 backend files, and the frontend is React with 2 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/main.py` has 1291 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 High | Frontend | `frontend/src/App.tsx` has 1800 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | The backend has 6 source files but no `routers/` (or `routes/`) folder. | Group endpoints by resource in a `routers/` folder (`auth.py`, `users.py`, `admin.py`, `groups.py`) and include them from `main.py`. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| Low | Repository | Loose files at the repository root: `Timestamps_and_Notes.pdf`, `admin_ss.pdf`, `crud_notes.md`, `users_ss.pdf`. | Keep the root for README, license, config files and the top-level folders. Put reports, screenshots and notes in `docs/`. |
| Low | Documentation | The README does not describe: live URLs. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |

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
