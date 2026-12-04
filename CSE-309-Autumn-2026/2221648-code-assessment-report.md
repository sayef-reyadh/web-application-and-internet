# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2221648 |
| **Name** | Sk Safia Anjum Saba |
| **Section** | Section 6 |
| **Project (repository name)** | Gradeflow |
| **Total marks out of 40** | **28.25** |
| **Repository** | [https://github.com/Saba24000/Gradeflow](https://github.com/Saba24000/Gradeflow) |
| **Frontend** | [https://gradeflow-tau.vercel.app/](https://gradeflow-tau.vercel.app/) |
| **API documentation** | [https://gradeflow-tau.vercel.app/api/docs](https://gradeflow-tau.vercel.app/api/docs) |
| **Reviewed commit** | [d8340b3](https://github.com/Saba24000/Gradeflow/commit/d8340b38b23362c693cc7bdf52f4e4479e5cb590) |

## Marks Overview

Your total is **28.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 5.5 | $\color{red}{\textbf{-4.5}}$ |
| Authentication and JWT | 5 | 3.75 | $\color{red}{\textbf{-1.25}}$ |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **24.25** | $\color{red}{\textbf{-5.75}}$ |
| **Code defense viva (out of 10)** (original 2, grace +2) | **10** | **4** | $\color{red}{\textbf{-6}}$ |
| **Total final project** | **40** | **28.25** | $\color{red}{\textbf{-11.75}}$ |

Deductions that were waived and not applied are explained in [Waived Deductions and Advice](#waived-deductions-and-advice).

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 5.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Findings](#findings). |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 0.5 | $\color{red}{\textbf{-1.5}}$ | Authenticated API routes responded, but the submitted API-documentation route returned 404, so the documented contract could not be exercised. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Findings](#findings). |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 0.5 | $\color{red}{\textbf{-1.5}}$ | A normal user assignment list returned HTTP 500 during live testing, so the core assignment workflow failed. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Findings](#findings). |

### Authentication and JWT: 3.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | Rotation or revocation logic found. A logout route exists, but it does not clearly revoke the session server-side. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.75 | - | Marks carried over from the earlier assessment. |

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
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | No secrets found, but there is no .env.example listing the required variables.. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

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

The original form contained placeholder links. The repository and deployment links above were supplied later by email. The corrected repository contains a React/TypeScript frontend and a FastAPI backend with authentication, assignment, group and admin routes.

## Confirmed Behavior

- All five submitted accounts logged in. Both admin accounts reached the admin statistics endpoint, while all three user accounts were denied access. Altered JWT signatures were rejected.
- The frontend and API health route responded. Authenticated group and session lists responded for the tested admin and user accounts.
- The backend implements bcrypt password hashing, signed access tokens, profile/password routes and role checks. The frontend and backend are separated into their own folders.

## Findings

- 🔴 A normal user's assignment list returned HTTP 500, although the admin list returned HTTP 200. The assessed assignment code refers to `assigned_to_id`, which is absent from the assessed assignment model. Align the model, schema and deployed database.
- 🔴 Logout returned success, but the same access token still reached the current-user endpoint. Revoke the relevant session on logout and check session validity on protected requests so a logged-out token cannot continue to be used.
- 🔴 An owner-created disposable group was hidden from a nonmember, but adding the viewer returned HTTP 500. Fix the member-add workflow; the test group was deleted and its deletion verified.
- 🔴 The assessed assignment update route permits any group member to update a group assignment without checking the member's viewer/editor permissions. Use the group authorization checks consistently.
- 🔴 The backend contains a fallback signing secret and seeded accounts with hard-coded credentials. Require production secrets from the environment, remove embedded passwords, and use controlled demo-account provisioning.
- 🔴 The submitted API documentation URL returned HTTP 404. Expose the documentation route or provide a working API specification for verification.
- 🔴 The original form submission used placeholders instead of the repository, frontend and API links. A three-mark implementation penalty was due for this, but it was waived and is not applied (see Waived Deductions and Advice below).
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Rotation or revocation logic found. A logout route exists, but it does not clearly revoke the session server-side. Rotate the refresh token on every use, reject a reused token and revoke it on logout.

## Future Scope

- Fix and deploy the normal-user assignment workflow, then verify its create, read, update and delete behavior with separate accounts.
- Exercise the group permission matrix and session revocation with live demo accounts.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the corrected repository and deployment. No penalty is applied to this mark; the submission penalty was waived. The mark is provisional where the findings above show failed or unverified live behavior. No component-level marks are disclosed here.

## Waived Deductions and Advice

🔴 No marks were deducted for this mistake, but 3 implementation marks and 1.5 report marks were supposed to be deducted under the course rules. The 3 implementation marks were for the wrong form submission (the original form contained placeholder links instead of the repository, frontend and API links). The 1.5 report marks were for the wrong submission (the template PDF was submitted and the corrected report was sent later by email). Both were waived as a one-time decision, so neither is applied to your marks.

Please be careful in future. Submit exactly what is asked, check every link and attachment before you submit, and keep to deadlines. In another course, or in a job or career opportunity, a wrong or late submission may not be forgiven, and it could cost you marks, a contract or a chance you want. Treat this as a lesson, not a precedent.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- **Issue:** HTTP 5xx during browsing: GET /api/assignments.
- Error text shown: /: "Internal Server Error".

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. A page requested while signed in as a demo user1 triggers a server error.**

![A page requested while signed in as a demo user1 triggers a server error.](screenshots/2221648/server_error.png)

- **API call / response:** `GET /api/assignments` returned HTTP 500 with body `Internal Server Error`.
- **What failed:** While signed in as a demo user1 account the page `/` called an API route that crashed on the server (HTTP 5xx).
- **Why it could not be assessed further:** The data or action behind that page could not load, so the related workflow could not be verified end to end and was not credited. Catch the error, fix the route (often a missing column, unhandled null or database error) and retest.
- **Demo video:** No demo video was submitted, so there was no alternative recording from which to assess the functionality that could not be tested live.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/signup` returned HTTP 200).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: /; visible error text on: /.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was still shown.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2221648/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2221648/signup_dashboard.png)

**A page that triggered a server error for the new user.**

![A page that triggered a server error for the new user.](screenshots/2221648/signup_server_error.png)

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 200) | A new user can register and sign in. |
| API record tests | Could not run (no reachable OpenAPI schema) | No usable API schema or login. |
| Pages opened after sign-in | 5 pages, 3 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2221648/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2221648/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2221648/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- Fix server errors (HTTP 5xx): GET /api/assignments. Catch exceptions and return a clear 4xx message for bad input.
- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- After sign-out, clear the stored token and redirect protected pages to the login page.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 18 Available, 8 Partial, 1 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth.py:10`, `backend/auth.py:21`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth.py:10`, `backend/auth.py:21`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth.py:9`, `backend/auth.py:50`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth.py:18`) |
| Token contains the user id and role | Available | Live token claims: email, exp, role, sub, type. (`backend/auth.py:9`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth.py:96`, `backend/auth.py:8`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh token returned in the JSON body (stored by JavaScript). (`backend/auth.py:57`, `backend/models.py:31`) |
| Refresh-token rotation or revocation | Available | Rotation or revocation logic found. (`backend/models.py:39`, `backend/routers/auth.py:146`) |
| Logout really invalidates the session | Partial | A logout route exists, but it does not clearly revoke the session server-side. (`backend/routers/auth.py:262`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/crud.py:7`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (23 places). (`backend/crud.py:7`, `backend/rbac.py:14`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (editor, owner, viewer) are defined and enforced in 4 place(s). (`backend/routers/groups.py:58`, `backend/routers/groups.py:125`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/routers/assignments.py:96`) |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:38`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:37`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:60`) |
| Ban and unban with a reason | Partial | Ban found; missing unban. (`backend/routers/admin.py:27`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:86`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/routers/admin.py:96`, `backend/routers/admin.py:119`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/routers/auth.py:21`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Partial | A hosted SQL driver is configured. A .db file is also committed (sql_app.db). (`backend/database.py:13`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Partial | UI covers: loading, error. Missing: empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 16 Pass, 1 Fail, 1 Needs attention, 1 Notes (19 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

*The API docs are not reachable, so the route list was rebuilt from the repository source; routes that exist only at runtime are not covered.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: email, exp, role, sub, type | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh token delivery | httpOnly cookie or hashed server-side token | refresh token returned in the JSON body (stored by JavaScript) | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 18 session(s) | Pass |
| JWT | Refresh endpoint | a refresh route | no refresh route in the API docs | 🔴 **Fail** |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (4) | 403 for every route | HTTP 403 x4 | Pass |
| RBAC | Admin calls the same routes | 2xx | 4 of 4 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (3, sentinel id, empty body) | 403 for every route | HTTP 403 x3 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Protected page after signing out | login page | still shown for admin1, admin2 | Needs attention |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Refresh token delivery:** A token in JavaScript-readable storage can be stolen by XSS; prefer an httpOnly cookie.
- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2221648/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2221648/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2221648/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: the API schema was not reachable, so routes could not be discovered. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `click:Coursework View`, `click:Study Groups & RBAC`, `click:User & Role Control`.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** 22 routes were called with each signed-in account (routes rebuilt from the repository source). **7** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/admin/stats` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/users` | user1, user2, user3 | admin1, admin2 |
| `PATCH /api/admin/users/{user_id}/role` | user1, user2, user3 | admin1, admin2 |
| `PATCH /api/admin/users/{user_id}/ban` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/bulk-ban` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/audit-logs` | user1, user2, user3 | admin1, admin2 |

- **Group permissions:** not testable live (the API schema was not reachable, so routes could not be discovered).
- **Code review:** roles in code: admin, editor, user, viewer; role-based checks found in 10 place(s).

![admin1 view of /](screenshots/2221648/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2221648/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2221648/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

![Page `/` opened as the demo user1: the API call GET /api/assignments returned HTTP 500 (account details masked).](screenshots/2221648/issue_page_1.png)

*Page `/` opened as the demo user1: the API call GET /api/assignments returned HTTP 500 (account details masked).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Logout really invalidates the session** - On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.
- 🔴 **Hosted database (not a SQLite file)** - Use a hosted Postgres database (Neon or Supabase) through `DATABASE_URL`; a SQLite file does not survive Vercel restarts.
- 🔴 **Responsive layout with loading, error and empty states** - Add loading, error and empty states to every page, and responsive layout rules for phone widths.

### Folder and Codebase Structure Review

Scan of the final repository (41 tracked files, 12 backend source files, 7 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 7 backend files, and the frontend is React with 7 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- Frontend has: `components/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Frontend | `frontend/src/App.tsx` has 1892 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 High | Repository | Committed database file: `sql_app.db`. | Remove it from Git (`git rm --cached`) and add it to `.gitignore`. Keep only source files and `.env.example` in the repository. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | TypeScript `any` is used 19 times, which removes type safety. | Define interfaces in `types/` that mirror the API schemas, and replace `any` with them (or `unknown` plus a type guard). |
| 🔴 Medium | Repository | Committed build output: `frontend/dist/api/docs/index.html` and 2 more. | Remove it from Git (`git rm --cached`) and add it to `.gitignore`. Keep only source files and `.env.example` in the repository. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
| Low | Frontend | `frontend/tsconfig.json` does not enable `"strict": true`. | Turn on strict mode so the compiler catches missing types and null errors. |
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
