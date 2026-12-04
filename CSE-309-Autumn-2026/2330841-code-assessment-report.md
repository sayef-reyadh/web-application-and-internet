# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2330841 |
| **Name** | Maishatul Jikri Oishi |
| **Section** | Section 5 |
| **Project (repository name)** | 2330841-maishatul-FindIt- |
| **Total marks out of 40** | **35.75** |
| **Repository** | [https://github.com/maishatuljikri/2330841-maishatul-FindIt-](https://github.com/maishatuljikri/2330841-maishatul-FindIt-) |
| **Frontend** | [https://2330841-maishatul-findit.vercel.app/](https://2330841-maishatul-findit.vercel.app/) |
| **API documentation** | [https://2330841-maishatul-findit.vercel.app/docs](https://2330841-maishatul-findit.vercel.app/docs) |
| **Reviewed commit** | [6d1b8d6](https://github.com/maishatuljikri/2330841-maishatul-FindIt-/commit/6d1b8d69e06adc088f1ee1f691d6565421405cbf) |

## Marks Overview

Your total is **35.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 2.25 | $\color{red}{\textbf{-2.75}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| **Implementation (out of 30)** | **30** | **26** | $\color{red}{\textbf{-4}}$ |
| **Code defense viva (out of 10)** (original 6, grace +1.5) | **10** | **7.5** | $\color{red}{\textbf{-2.5}}$ |
| Grace marks added to the final project | - | +2.25 | - |
| **Total final project** | **40** | **35.75** | $\color{red}{\textbf{-4.25}}$ |

Grace marks: **+2.25** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 35.75 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. Grace: 1 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 0.5 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. Grace: 2 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. Grace: 1 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 2.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 0 | $\color{red}{\textbf{-2}}$ | No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0 | $\color{red}{\textbf{-1}}$ | No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Frontend sources use 0 organizational folders (none). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 7.5 out of 10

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

FastAPI backend (16 Python files, 4 module groups); frontend with 5 source files.

Strong areas in the reviewed evidence: refresh, logout and revocation, admin features, admin safeguards, secrets, frontend/backend separation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **API documentation and live API contract:** The deployed API schema responded but no submitted account could authenticate. Expose a working API documentation route, keep it in sync with the deployed routes and verify each documented route against the live deployment.
- 🔴 **Live authentication and role denial:** 0 of 5 submitted accounts logged in; no comparable admin-versus-user check was recorded. Make every submitted demo account log in on the deployed system. No marks were deducted for this submission mistake; grace marks were given.
- 🔴 **Core workflow behavior:** No authenticated workflow could be exercised. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Persistence could not be observed because authenticated access failed. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Frontend organization:** Frontend sources use 0 organizational folders (none). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Group access types (create, edit, delete combinations):** No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- 🔴 **Group owner and nonmember isolation:** No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 0 logged in; 0 admin account(s) reached the admin check and 0 ordinary account(s) were denied. Frontend: HTTP 200.
- All five submitted login attempts returned HTTP 500 during the API check, and the public items endpoint also returned HTTP 500. Authenticated security behavior remains unverified.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 4 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- **Issue:** HTTP 5xx during browsing: GET /api/admin/overview; GET /api/admin/students; GET /api/auth/me; GET /api/auth/profile; GET /api/items.
- **Issue:** Login with the submitted credentials was rejected for user3(HTTP 403).

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. The submitted user 3 demo account is banned or deactivated on the deployed system, so sign-in was refused (HTTP 403).**

![The submitted user 3 demo account is banned or deactivated on the deployed system, so sign-in was refused (HTTP 403).](screenshots/2330841/login_problem.png)

- **API call / response:** `POST /api/auth/login` returned HTTP 403 with body `{"detail":"This account has been suspended."}`.
- **What failed:** The submitted user 3 demo account is banned or deactivated on the deployed system, so sign-in was refused (HTTP 403).
- **Why it could not be assessed further:** The other 4 submitted account(s) did sign in, so testing continued with them; this account's role could not be verified. Reactivate the account (or replace it with a working demo account) and resubmit for reassessment.
- **Demo video:** A demo video link was submitted, but it is a no-marks item and cannot substitute for live testing of the deployed system.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Login Combinations Retried

- **Submitted accounts retried:** each failing account was retried with the ID as submitted, trimmed, lower-cased, email-only and local-part forms, the password with labels or quotes removed, and with the ID and password fields swapped.
  - user3: no login response in any combination.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/register` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was still shown.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2330841/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2330841/signup_dashboard.png)

### Evaluation of Demo Accounts That Did Not Work

The user3 demo account is suspended on the live system (HTTP 403).

- **Evaluated from the video:** because a demo video was submitted, the affected roles or features were evaluated based on the video submission.
- **What to send:** working credentials for every role, so they can be tested live.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 4 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| API record tests | Could not run (API login failed for user1 and admin1) | No usable API schema or login. |
| Read-only API sweep (GET routes) | 7 routes checked, 5 server errors | No GET route should crash. |
| Pages opened after sign-in | 4 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2330841/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2330841/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2330841/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Make every submitted demo ID and password work on the live site, and re-enter any value that was rejected.
- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- Fix server errors (HTTP 5xx): /api/admin/overview, /api/admin/students, /api/auth/me, /api/auth/profile. Catch exceptions and return a clear 4xx message for bad input.
- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- After sign-out, clear the stored token and redirect protected pages to the login page.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 21 Available, 2 Partial, 4 Not available (27 items).

**Not available (required items):** Only the owner can delete, rename or manage members; Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server; Role change; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/routers/auth.py:633`, `backend/app/security.py:17`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/routers/auth.py:633`, `backend/app/security.py:17`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/security.py:53`, `backend/app/security.py:58`) |
| Access token is a signed JWT | Available | Signed JWT access tokens are created. (`backend/app/dependencies.py:8`, `backend/app/dependencies.py:48`) |
| Short access-token lifetime (15 minutes or less) | Partial | Access-token lifetime could not be read from the code. |
| Token contains the user id and role | Available | Token payload has user id yes and role yes. (`backend/app/dependencies.py:8`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Token decoded in a dependency and rejected with 401. (`backend/app/security.py:122`, `backend/app/dependencies.py:11`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Hashed server-side refresh token found. (`backend/app/models.py:126`, `backend/app/models.py:149`) |
| Refresh-token rotation or revocation | Available | Rotation or revocation logic found. (`backend/app/models.py:181`, `backend/app/models.py:185`) |
| Logout really invalidates the session | Available | Logout invalidates the session on the server. (`backend/app/routers/auth.py:486`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/dependencies.py:83`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (10 places). (`backend/app/dependencies.py:92`, `backend/app/dependencies.py:97`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | 🔴 **Not available** | No group feature with different member permissions found. |
| Only the owner can delete, rename or manage members | 🔴 **Not available** | No group to apply owner-only rules to. |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:376`, `frontend/src/App.tsx:490`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/routers/admin.py:38`) |
| Users list with search, filters and pagination | Available | No admin users list found. |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/routers/admin.py:16`) |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/routers/admin.py:175`, `backend/app/routers/admin.py:179`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/main.py:290`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:14`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 4 Pass, 1 Fail (5 checks).

**API sign-in:** admin1: could not sign in (login HTTP 500); user1: could not sign in (login HTTP 500); user2: could not sign in (login HTTP 500).

*No account could sign in through the API, so only anonymous checks were run.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 500 | 🔴 **Fail** |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Protected page after signing out | login page | still shown for admin1, admin2, user1, user2 | Needs attention |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/overview` | HTTP not run | HTTP not run |  |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2330841/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).](screenshots/2330841/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2330841/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2330841/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 4 of 5 submitted accounts signed in (could not sign in: user3).
- **Pages that mention groups, teams, members, roles or permissions:** `/`.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** not run (fewer than two submitted accounts could sign in through the API).
- **Group permissions:** not testable live (no group or team feature with member routes was found in the API schema).
- **Code review:** roles in code: admin, user; role-based checks found in 6 place(s).

![admin1 view of /](screenshots/2330841/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2330841/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 2; tokens, passwords and email addresses removed).](screenshots/2330841/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 2; tokens, passwords and email addresses removed).*

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 2 of 2; tokens, passwords and email addresses removed).](screenshots/2330841/issue_api_2.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 2 of 2; tokens, passwords and email addresses removed).*

![Sign-in with the submitted user3 credentials was rejected: "Independent University, Bangladesh STUDENT COMMUNITY SERVICE University website IUB Lost & Found Browse items How it works Safety tips Stude" (account details masked).](screenshots/2330841/issue_login_1.png)

*Sign-in with the submitted user3 credentials was rejected: "Independent University, Bangladesh STUDENT COMMUNITY SERVICE University website IUB Lost & Found Browse items How it works Safety tips Stude" (account details masked).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Invalid token on a protected route:** HTTP 500. 
- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Only the owner can delete, rename or manage members** - not available. Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - not available. Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.

### Folder and Codebase Structure Review

Scan of the final repository (64 tracked files, 11 backend source files, 4 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 7 backend files, and the frontend is React with 4 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Frontend | `frontend/src/App.tsx` has 1569 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | `backend/app/routers/auth.py` has 657 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | Route handlers talk to the database directly (34 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | No `components/` or `pages/` folders; 4 source files sit together. | Use `pages/` (one per route), `components/` (reusable UI), `hooks/`, `api/` (all HTTP calls), `context/` (auth state) and `types/`. |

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
