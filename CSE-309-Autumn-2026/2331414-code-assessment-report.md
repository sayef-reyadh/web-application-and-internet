# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2331414 |
| **Name** | Shakibur Rahman |
| **Section** | Section 6 |
| **Project (repository name)** | bd-tourist-guide |
| **Total marks out of 40** | **35.5** |
| **Repository** | [https://github.com/shr890sr/bd-tourist-guide](https://github.com/shr890sr/bd-tourist-guide) |
| **Frontend** | [https://bd-tourist-guide-mvp-assessment.vercel.app/](https://bd-tourist-guide-mvp-assessment.vercel.app/) |
| **API documentation** | [https://bd-tourist-guide-backend.vercel.app/api/docs](https://bd-tourist-guide-backend.vercel.app/api/docs) |
| **Reviewed commit** | [0589ee9](https://github.com/shr890sr/bd-tourist-guide/commit/0589ee9c226e3c7bf74e89c23fcf25315f69beb9) |

## Marks Overview

Your total is **35.5 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| RBAC and group permissions | 5 | 4 | $\color{red}{\textbf{-1}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| **Implementation (out of 30)** | **30** | **27.5** | $\color{red}{\textbf{-2.5}}$ |
| **Code defense viva (out of 10)** (original 6, grace +2) | **10** | **8** | $\color{red}{\textbf{-2}}$ |
| **Total final project** | **40** | **35.5** | $\color{red}{\textbf{-4.5}}$ |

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

### Authentication and JWT: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.5 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 4 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 1 | $\color{red}{\textbf{-1}}$ | Member permissions or roles (member) are defined, but enforcement in the routes was found only once. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.75 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Frontend sources use 2 organizational folders (components, pages). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | README run instructions not found. Document how to install and run the project, including environment variables. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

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

FastAPI backend (12 Python files, 4 module groups); frontend with 14 source files; frontend folders: components, pages.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, access-token lifetime and validation, refresh, logout and revocation, server-side role checks.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Admin features:** Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks.
- 🔴 **Frontend organization:** Frontend sources use 2 organizational folders (components, pages). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Run documentation:** README run instructions not found. Document how to install and run the project, including environment variables.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Group access types (create, edit, delete combinations):** Member permissions or roles (member) are defined, but enforcement in the routes was found only once. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Future Scope

- Document how to install and run the project, including environment variables.
- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 1 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/destinations, /api/groups) and then cleaned up where a delete route existed.
- Access token still accepted after logout (admin1, admin2).

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 6 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 16 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/destinations` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/api/groups` | HTTP 201 | HTTP 200 | not run | HTTP 204 then 404 | 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2331414/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2331414/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2331414/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2331414/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 16 Available, 6 Partial, 5 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; Frontend route guards and role-based menus; Overview statistics; Role change; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`mvp-assessment/backend/auth.py:12`, `mvp-assessment/backend/auth.py:25`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`mvp-assessment/backend/auth.py:12`, `mvp-assessment/backend/auth.py:25`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`mvp-assessment/backend/auth.py:11`, `mvp-assessment/backend/auth.py:42`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`mvp-assessment/backend/auth.py:23`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sid, sub. (`mvp-assessment/backend/auth.py:11`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`mvp-assessment/backend/auth.py:81`, `mvp-assessment/backend/auth.py:10`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`mvp-assessment/backend/main.py:72`, `mvp-assessment/backend/main.py:123`) |
| Refresh-token rotation or revocation | Partial | Live: the old refresh token still worked after use (no rotation). (`mvp-assessment/backend/auth.py:63`, `mvp-assessment/backend/main.py:128`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`mvp-assessment/backend/main.py:136`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`mvp-assessment/backend/auth.py:39`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (8 places). (`mvp-assessment/backend/auth.py:99`, `mvp-assessment/backend/auth.py:100`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Partial | Member permissions or roles (member) are defined, but enforcement in the routes was found only once. (`mvp-assessment/backend/routers/groups.py:30`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`mvp-assessment/backend/routers/destinations.py:63`) |
| Frontend route guards and role-based menus | 🔴 **Not available** | No route guards or role-based menus found. |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Partial | Users list found; has role filter, status filter, pagination; missing search. Live API route: `GET /api/admin/users`. (`mvp-assessment/backend/routers/admin.py:19`) |
| Ban and unban with a reason | Partial | Ban found; missing a reason. (`mvp-assessment/backend/routers/admin.py:25`) |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`mvp-assessment/backend/routers/admin.py:32`, `mvp-assessment/backend/routers/admin.py:33`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`mvp-assessment/backend/schemas.py:5`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:8`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Partial | UI covers: error, empty, responsive. Missing: loading. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 18 Pass, 3 Fail (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sid, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 200 | 🔴 **Fail** |
| JWT | Logout call | 2xx | HTTP 500 | 🔴 **Fail** |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (2) | 403 for every route | HTTP 403 x2 | Pass |
| RBAC | Admin calls the same routes | 2xx | 2 of 2 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (1, sentinel id, empty body) | 403 for every route | HTTP 403 x1 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x3 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to the login page | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Old refresh token replayed after use:** The old refresh token still works, so a stolen token could be reused (no rotation).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** redirected to the login page.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2331414/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/users` without a token: HTTP 401 (denied).](screenshots/2331414/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/users` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2331414/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to the login page (account details masked).](screenshots/2331414/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to the login page (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group item route that the members could act on was found. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `/admin`, `/dashboard`, `/groups`, `click:Groups`.
- **Different screens for different accounts:** `/dashboard` (blocked for admin1, admin2, user1, user2, user3).
- **API:** 17 routes were called with each signed-in account (published schema). **3** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/admin/users` | admin2, user1, user2, user3 | admin1 |
| `PUT /api/admin/users/{user_id}/ban` | admin2, user1, user2, user3 | admin1 |
| `GET /api/admin/audit-logs` | admin2, user1, user2, user3 | admin1 |

- **Group permissions:** not testable live (no group item route that the members could act on was found).
- **Code review:** roles in code: admin, member, ck_group_member_role; role-based checks found in 2 place(s).

![admin1 view of /dashboard](screenshots/2331414/hand_ui_admin1_1.png)

![admin1 view of /](screenshots/2331414/hand_ui_admin1_2.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2331414/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Old refresh token replayed after use:** HTTP 200. The old refresh token still works, so a stolen token could be reused (no rotation).
- 🔴 **Logout call:** HTTP 500. 

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **Frontend route guards and role-based menus** - not available. Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **Responsive layout with loading, error and empty states** - Add loading, error and empty states to every page, and responsive layout rules for phone widths.

### Folder and Codebase Structure Review

Scan of the final repository (73 tracked files, 11 backend source files, 0 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. **Flagged:** other frameworks: express. The deployed app is built from `mvp-assessment/` (FastAPI backend, React TypeScript frontend), but the repository root also holds an older Node.js/Express backend (`backend/*.js`, root `package.json`) and a plain HTML/CSS/JS site (`index.html`). The stack rules allow only FastAPI and React with TypeScript, so remove the legacy project and keep the real one at the repository root.

**What is already good**

- Backend is split into: `routers/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | Route handlers talk to the database directly (21 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| Low | Documentation | The README does not describe: setup/run steps, environment variables. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |
| Low | Documentation | Report parts not found as files in the repository: PRD, SRS, TDD. | Keep the PRD, SRS and TDD (or a `FINAL_REPORT.md` that contains them) in `docs/` as the sample report shows. |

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
