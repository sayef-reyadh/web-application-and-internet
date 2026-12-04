# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2311108 |
| **Name** | Mst. Samia Alam |
| **Section** | Section 6 |
| **Project (repository name)** | 2311108-S6-IUBLink.git |
| **Total marks out of 40** | **33.25** |
| **Repository** | [https://github.com/samiaalam2004/2311108-S6-IUBLink.git](https://github.com/samiaalam2004/2311108-S6-IUBLink.git) |
| **Frontend** | [https://iublink-careerhub.vercel.app](https://iublink-careerhub.vercel.app) |
| **API documentation** | [https://2311108-s6-iub-link.vercel.app/docs](https://2311108-s6-iub-link.vercel.app/docs) |
| **Reviewed commit** | [e6bfe58](https://github.com/samiaalam2004/2311108-S6-IUBLink/commit/e6bfe58bcba163282c79798ca0d84f2ba0e36cdb) |

## Marks Overview

Your total is **33.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8.5 | $\color{red}{\textbf{-1.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 4 | $\color{red}{\textbf{-1}}$ |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **27.25** | $\color{red}{\textbf{-2.75}}$ |
| **Code defense viva (out of 10)** (original 4, grace +2) | **10** | **6** | $\color{red}{\textbf{-4}}$ |
| **Total final project** | **40** | **33.25** | $\color{red}{\textbf{-6.75}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 8.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 0.75 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 4 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 1 | $\color{red}{\textbf{-1}}$ | Member permissions or roles (member) are defined, but enforcement in the routes was found only once. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin routes exist with overview/statistics absent and filters present. Provide admin overview, statistics and filtered user lists behind server-side role checks. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 6 out of 10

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

FastAPI backend (41 Python files, 5 module groups); frontend with 19 source files; frontend folders: components, pages, services, types.

Strong areas in the reviewed evidence: api documentation and live api contract, password storage and login, refresh, logout and revocation, server-side role checks.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 3 of 5 submitted accounts logged in; ordinary users were denied the selected admin endpoint. Make every submitted demo account log in on the deployed system. No marks were deducted for this submission mistake; grace marks were given.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Admin features:** Admin routes exist with overview/statistics absent and filters present. Provide admin overview, statistics and filtered user lists behind server-side role checks.
- 🔴 **Group access types (create, edit, delete combinations):** Member permissions or roles (member) are defined, but enforcement in the routes was found only once. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 3 logged in; 2 admin account(s) reached the admin check and 1 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 3 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/groups, /api/posts) and then cleaned up where a delete route existed.
- **Issue:** Login with the submitted credentials was rejected for user2(HTTP 401), user3(HTTP 401).

### Login Combinations Retried

- **Submitted accounts retried:** each failing account was retried with the ID as submitted, trimmed, lower-cased, email-only and local-part forms, the password with labels or quotes removed, and with the ID and password fields swapped.
  - user2: rejected in every combination (HTTP 422).
  - user3: rejected in every combination (HTTP 401, 422).

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/register` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** control not found.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2311108/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2311108/signup_dashboard.png)

### Evaluation of Demo Accounts That Did Not Work

The user2 and user3 demo accounts were rejected by the live login (HTTP 401/422).

- **Evaluated from the video:** because a demo video was submitted, the affected roles or features were evaluated based on the video submission.
- **What to send:** working credentials for every role, so they can be tested live.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 3 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 8 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 3 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/posts` | HTTP 201 | HTTP 404 | HTTP 200 | HTTP 200 then 404 | not tested |
| `/api/groups` | HTTP 201 | not run | not run | no delete route | not tested |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2311108/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2311108/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2311108/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Make every submitted demo ID and password work on the live site, and re-enter any value that was rejected.
- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- `/api/groups` has no working delete route, so test records cannot be cleaned up. Add a delete route (with ownership checks).
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 19 Available, 5 Partial, 3 Not available (27 items).

**Not available (required items):** Overview statistics; Role change; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth/security.py:12`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth/security.py:12`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/auth/security.py:16`, `backend/auth/security.py:30`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth/permissions.py:1`, `backend/auth/security.py:10`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/config/settings.py:19`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sub. (`backend/auth/permissions.py:1`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth/security.py:50`, `backend/auth/permissions.py:3`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`backend/auth/request_info.py:22`, `backend/auth/request_info.py:34`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/crud/session_crud.py:26`, `backend/crud/session_crud.py:39`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/routes/auth.py:35`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/auth/permissions.py:11`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (7 places). (`backend/auth/permissions.py:34`, `backend/routes/admin.py:6`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Partial | Member permissions or roles (member) are defined, but enforcement in the routes was found only once. (`backend/crud/group_crud.py:37`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/services/group_service.py:46`) |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:160`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Partial | Users list found; has search, status filter, pagination; missing role filter. Live API route: `GET /api/admin/users`. (`backend/routes/admin.py:34`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routes/admin.py:9`) |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/auth/permissions.py:30`, `backend/services/admin_service.py:26`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/schemas/group.py:7`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Partial | localhost appears only as an environment fallback. (`frontend/src/services/api.ts:2`) |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`.env.example:1`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Notes (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: could not sign in (login HTTP 401).

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 14.8 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 10 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (2) | 403 for every route | HTTP 403 x2 | Pass |
| RBAC | Admin calls the same routes | 2xx | 2 of 2 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (3, sentinel id, empty body) | 403 for every route | HTTP 403 x3 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | the page rendered for the ordinary user | Needs attention |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** the page rendered for the ordinary user.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2311108/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/posts` without a token: HTTP 401 (denied).](screenshots/2311108/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/posts` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2311108/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the page rendered for the ordinary user (account details masked).](screenshots/2311108/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the page rendered for the ordinary user (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 3 of 5 submitted accounts signed in (could not sign in: user2, user3).
- **Pages that mention groups, teams, members, roles or permissions:** none were found in the navigation.
- **API:** 17 routes were called with each signed-in account (published schema). **5** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/admin/posts` | user1 | admin1, admin2 |
| `PATCH /api/admin/posts/{post_id}/review` | user1 | admin1, admin2 |
| `GET /api/admin/users` | user1 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/ban` | user1 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/unban` | user1 | admin1, admin2 |

- **Group permissions:** not testable live (no group or team feature with member routes was found in the API schema).
- **Code review:** roles in code: admin, user, owner, member; role-based checks found in 6 place(s).

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Sign-in with the submitted user2 credentials was rejected: "IUBLink Login Welcome back to IUBLink! Email Address Password Invalid email or password Login Don't have an account? Register here Back to H" (account details masked).](screenshots/2311108/issue_login_1.png)

*Sign-in with the submitted user2 credentials was rejected: "IUBLink Login Welcome back to IUBLink! Email Address Password Invalid email or password Login Don't have an account? Register here Back to H" (account details masked).*

![Sign-in with the submitted user3 credentials was rejected (HTTP 401): "{"detail":"Invalid email or password"}" (account details masked).](screenshots/2311108/issue_login_2.png)

*Sign-in with the submitted user3 credentials was rejected (HTTP 401): "{"detail":"Invalid email or password"}" (account details masked).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No localhost URLs in the frontend** - Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

### Folder and Codebase Structure Review

Scan of the final repository (89 tracked files, 41 backend source files, 18 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 16 backend files, and the frontend is React with 18 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `api/`, `config/`, `crud/`, `database/`, `models/`, `routes/`, `schemas/`, `services/`.
- Frontend has: `components/`, `pages/`, `services/`, `types/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Frontend | `frontend/src/App.tsx` has 830 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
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
