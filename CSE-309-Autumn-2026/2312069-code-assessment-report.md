# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2312069 |
| **Name** | Jerin Meharuba |
| **Section** | Section 6 |
| **Project (repository name)** | Smart-Travel-Expense-Manager |
| **Total marks out of 40** | **28.5** |
| **Repository** | [https://github.com/jerin-meharuba/Smart-Travel-Expense-Manager](https://github.com/jerin-meharuba/Smart-Travel-Expense-Manager) |
| **Frontend** | [https://smart-travel-expense-manager.vercel.app/](https://smart-travel-expense-manager.vercel.app/) |
| **API documentation** | [https://smart-travel-expense-manager.vercel.app/docs](https://smart-travel-expense-manager.vercel.app/docs) |

## Marks Overview

Your total is **28.5 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 2.5 | $\color{red}{\textbf{-2.5}}$ |
| RBAC and group permissions | 5 | 3.5 | $\color{red}{\textbf{-1.5}}$ |
| Security and admin | 5 | 3 | $\color{red}{\textbf{-2}}$ |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **23.5** | $\color{red}{\textbf{-6.5}}$ |
| **Code defense viva (out of 10)** (original 3, grace +1.5) | **10** | **4.5** | $\color{red}{\textbf{-5.5}}$ |
| Grace marks added to the final project | - | +0.5 | - |
| **Total final project** | **40** | **28.5** | $\color{red}{\textbf{-11.5}}$ |

Grace marks: **+0.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 28.5 out of 40.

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

### Authentication and JWT: 2.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live token lifetime: 60 minutes (requirement: 15 or less). Live: missing, invalid, edited and unsigned tokens were rejected. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Refresh exists but no rotation or revocation found. A logout route exists, but it does not clearly revoke the session server-side. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |

### RBAC and group permissions: 3.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 1 | $\color{red}{\textbf{-1}}$ | A group-like feature exists, but no distinct per-member permission combinations were found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |

### Security and admin: 3 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin user-management endpoints exist; a complete live dashboard was not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | Admin self-management is blocked, but the complete ban and role-safety matrix was not found. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | A default secret is hard-coded as a fallback (backend/app/config.py:8). The app should refuse to start without a real secret from the environment.. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Code quality and organization: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 4.5 out of 10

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
- **Authentication/JWT:** The backend implements Argon2 password hashing and signed JWT authentication; submitted accounts successfully logged in during the API check.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and admin features were reviewed in the assessed source.

## Findings

- 🔴 The signing key has a development fallback. Require an environment-provided secret in production.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Access tokens:** Live token lifetime: 60 minutes (requirement: 15 or less). Live: missing, invalid, edited and unsigned tokens were rejected. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request.
- 🔴 **Refresh tokens:** A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Refresh exists but no rotation or revocation found. A logout route exists, but it does not clearly revoke the session server-side. Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Group access types (create, edit, delete combinations):** A group-like feature exists, but no distinct per-member permission combinations were found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- 🔴 **Group owner and nonmember isolation:** Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- Admin and user logins succeeded, and the selected admin endpoint denied the verified ordinary user account. One account submitted as a user reported an admin role, and another submitted user login returned HTTP 401.
- The revised overall mark is provisional; full travel/expense workflows, cross-user mutations and session revocation were not independently verified live.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/v1/trips) and then cleaned up where a delete route existed.

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. Signing in with the submitted user 3 demo account was rejected by the deployed API (HTTP 401).**

![Signing in with the submitted user 3 demo account was rejected by the deployed API (HTTP 401).](screenshots/2312069/login_problem.png)

- **API call / response:** `POST /api/v1/auth/login` returned HTTP 401 with body `{"detail":"Invalid email or password"}`.
- **What failed:** Signing in with the submitted user 3 demo account was rejected by the deployed API (HTTP 401).
- **Why it could not be assessed further:** The other 4 submitted account(s) did sign in, so testing continued with them; this account's role could not be verified. Confirm the demo credentials are correct for the deployed database (or reset them) and resubmit for reassessment.
- **Demo video:** A demo video link was submitted, but it is a no-marks item and cannot substitute for live testing of the deployed system.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Login Combinations Retried

- **Submitted accounts retried:** each failing account was retried with the ID as submitted, trimmed, lower-cased, email-only and local-part forms, the password with labels or quotes removed, and with the ID and password fields swapped.
  - user3: rejected in every combination (HTTP 401).

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/v1/auth/register` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** control not found.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2312069/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2312069/signup_dashboard.png)

### Corrected Credentials After Your Email (2 Dec 2026)

You emailed that the password for one demo account (user3) was wrong in the original form and sent the correct one. Both the faculty record and the student form now hold the corrected value.

- **Retest:** all five demo accounts now sign in through the deployed frontend in a real browser.
- **API checks:** creating, reading, updating and deleting a trip worked; another user could not read, edit or delete it (HTTP 404). Creating expenses and budgets with generic test data returned HTTP 422 (validation), so those two workflows were not exercised end to end. My labelled test records were deleted afterwards.
- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 1 of 3 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 13 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/v1/trips` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 404, 404 |
| `/api/v1/expenses` | HTTP 422 | not run | not run | no delete route | not tested |
| `/api/v1/budgets` | HTTP 422 | not run | not run | no delete route | not tested |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2312069/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2312069/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2312069/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- `/api/v1/expenses` rejected generic test data (HTTP 422). Document the required fields in the API docs and make optional fields truly optional.
- `/api/v1/budgets` rejected generic test data (HTTP 422). Document the required fields in the API docs and make optional fields truly optional.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 10 Available, 12 Partial, 5 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; Overview statistics; Ban and unban with a reason; Role change; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/auth/security.py:6`, `backend/app/auth/security.py:16`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/auth/security.py:6`, `backend/app/auth/security.py:16`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/auth/security.py:5`, `backend/app/auth/security.py:29`) |
| Short access-token lifetime (15 minutes or less) | Partial | Live token lifetime: 60 minutes (requirement: 15 or less). (`backend/app/config.py:9`) |
| Token contains the user id and role | Partial | Live token claims: exp, sub. (`backend/app/auth/security.py:5`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/auth/security.py:35`, `backend/app/auth/dependencies.py:6`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. (`backend/app/admin/service.py:27`, `backend/app/admin/service.py:51`) |
| Refresh-token rotation or revocation | Partial | Refresh exists but no rotation or revocation found. |
| Logout really invalidates the session | Partial | A logout route exists, but it does not clearly revoke the session server-side. (`backend/app/auth/router.py:27`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/admin/bootstrap.py:17`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (4 places). (`backend/app/admin/router.py:10`, `backend/app/admin/router.py:16`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Partial | A group-like feature exists, but no distinct per-member permission combinations were found. |
| Only the owner can delete, rename or manage members | Partial | Owner-only delete/rename/manage-members rules not clearly found. |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:185`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Partial | Users list found, but no search, role/status filters or pagination. Live API route: `GET /api/v1/admin/users`. (`backend/app/admin/router.py:15`) |
| Ban and unban with a reason | 🔴 **Not available** | No admin ban/unban found. |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/admin/service.py:72`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/admin/schemas.py:5`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | A default secret is hard-coded as a fallback (backend/app/config.py:8). The app should refuse to start without a real secret from the environment. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Partial | localhost appears only as an environment fallback. (`frontend/src/services/api.ts:6`) |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:14`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 13 Pass, 3 Fail, 1 Needs attention, 1 Notes (18 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 60.0 minutes | 🔴 **Fail** |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: no; claims: exp, sub | Needs attention |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint | a refresh route | no refresh route in the API docs | 🔴 **Fail** |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (1) | 403 for every route | HTTP 403 x1 | Pass |
| RBAC | Admin calls the same routes | 2xx | 1 of 1 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (3, sentinel id, empty body) | 403 for every route | HTTP 403 x3 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (3 routes) | 403 or 404 | HTTP 404 x2 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Access-token lifetime (decoded, no secret needed):** Signing algorithm: HS256.
- **Token carries user id and role:** The role is not in the token; the server must load it from the database on every request.
- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2312069/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).](screenshots/2312069/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2312069/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2312069/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** none were found in the navigation.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** 28 routes were called with each signed-in account (published schema). **4** gave different access to different accounts, **4** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/v1/admin/users` | user1, user3 | admin1, admin2, user2 |
| `POST /api/v1/admin/users` | user1, user3 | admin1, admin2, user2 |
| `PATCH /api/v1/admin/users/{user_id}` | user1, user3 | admin1, admin2, user2 |
| `DELETE /api/v1/admin/users/{user_id}` | user1, user3 | admin1, admin2, user2 |

- **Group permissions:** not testable live (no group or team feature with member routes was found in the API schema).
- **Code review:** roles in code: admin; role-based checks found in 2 place(s).

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2312069/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Ban and unban with a reason** - not available. Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Token contains the user id and role** - Put the user id (`sub`) and the role in the token payload, and still reload the user from the database on each request so role changes and bans apply immediately.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Logout really invalidates the session** - On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Only the owner can delete, rename or manage members** - Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.
- 🔴 **No localhost URLs in the frontend** - Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

### Folder and Codebase Structure Review

Scan of the final repository (106 tracked files, 40 backend source files, 21 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 16 backend files, and the frontend is React with 21 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is organised in 7 feature modules with their own router/service files.
- Frontend has: `components/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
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
