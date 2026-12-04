# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2320353 |
| **Name** | Tanjina Akter Limo |
| **Section** | Section 6 |
| **Project (repository name)** | Student-internship-job-opportunity-platform |
| **Total marks out of 40** | **35.5** |
| **Repository** | [https://github.com/2320353-gif/Student-internship-job-opportunity-platform](https://github.com/2320353-gif/Student-internship-job-opportunity-platform) |
| **Frontend** | [https://2320353.vercel.app](https://2320353.vercel.app) |
| **API documentation** | [https://2320353.vercel.app/docs](https://2320353.vercel.app/docs) |
| **Reviewed commit** | [55709cc](https://github.com/2320353-gif/Student-internship-job-opportunity-platform/commit/55709cc2a4da081ab207ee52073583c36fd819d8) |

## Marks Overview

Your total is **35.5 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| RBAC and group permissions | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **28** | $\color{red}{\textbf{-2}}$ |
| **Code defense viva (out of 10)** (original 4, grace +2) | **10** | **6** | $\color{red}{\textbf{-4}}$ |
| Grace marks added to the final project | - | +1.5 | - |
| **Total final project** | **40** | **35.5** | $\color{red}{\textbf{-4.5}}$ |

Grace marks: **+1.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 35.5 out of 40.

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
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Admin-only access is checked on the server (17 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Owner-only rules found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Security and admin: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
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

FastAPI backend (17 Python files, 4 module groups); frontend with 20 source files; frontend folders: components, services, types.

Strong areas in the reviewed evidence: access-token lifetime and validation, refresh, logout and revocation, admin features, admin safeguards.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **API documentation and live API contract:** The deployed API schema responded but no submitted account could authenticate. Expose a working API documentation route, keep it in sync with the deployed routes and verify each documented route against the live deployment.
- 🔴 **Live authentication and role denial:** 0 of 5 submitted accounts logged in; no comparable admin-versus-user check was recorded. Make every submitted demo account log in on the deployed system.
- 🔴 **Core workflow behavior:** No authenticated workflow could be exercised. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Persistence could not be observed because authenticated access failed. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Live: the old refresh token still worked after use (no rotation). Live: the refresh token no longer works after logout. Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Admin role enforced on the server:** Admin-only access is checked on the server (17 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403.
- 🔴 **Group owner and nonmember isolation:** Owner-only rules found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Verify that data survives a redeploy or restart and document the production database setup.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 0 logged in; 0 admin account(s) reached the admin check and 0 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/groups, /api/internships) and then cleaned up where a delete route existed.
- **Group isolation issue:** a nonmember could read a group created by another user on `/api/groups`. Return 403 or 404 to nonmembers.
- Deleting a record on `/api/groups` returned a server error.
- Access token still accepted after logout (admin1, admin2).
- Horizontal overflow on 390px mobile viewport.

### Retest After Your Email (2 Dec 2026)

You emailed that the live login had been fixed (the submitted password was rejected) and sent the working IDs and passwords. The faculty record and the student form now hold the five accounts, including the corrected user 1 ID.

- **Retest result:** 5 of 5 demo accounts signed in through the browser (5 pages opened).
- **Ordinary user opening an admin page:** page rendered.
- **API record test:** 2 of 4 routes accepted a new test record.
- **Marks:** the live-testing, JWT, RBAC and admin parts were reassessed with these accounts; see the end-to-end sections below.

- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 4 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 18 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | Horizontal scrolling appears | Pages should fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/internships` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |
| `/internships` | HTTP 404 | not run | not run | no delete route | not tested |
| `/api/groups` | HTTP 201 | HTTP 200 | not run | HTTP 500 then 200 | 403 |
| `/groups` | HTTP 404 | not run | not run | no delete route | not tested |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2320353/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2320353/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2320353/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- After sign-out, clear the stored token and redirect protected pages to the login page.
- Revoke the session or token on sign-out so a copied token stops working.
- Fix the mobile layout so nothing is wider than the screen (use responsive widths and wrapping).
- On `/api/groups` a non-member could read a group. Return 403 or 404 unless the user is a member or an admin.
- Deleting on `/api/groups` crashed (HTTP 500). Handle related records and return a clean 204.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 21 Available, 5 Partial, 1 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth/security.py:10`, `backend/auth/security.py:25`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth/security.py:10`, `backend/auth/security.py:25`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth/security.py:11`, `backend/auth/security.py:51`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth/security.py:20`) |
| Token contains the user id and role | Available | Live token claims: email, exp, role, sub, type. (`backend/auth/security.py:11`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth/security.py:69`, `backend/auth/dependencies.py:16`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh token returned in the JSON body (stored by JavaScript). (`backend/models.py:51`, `backend/models.py:60`) |
| Refresh-token rotation or revocation | Partial | Live: the old refresh token still worked after use (no rotation). (`backend/models.py:62`, `backend/routers/admin.py:133`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/routers/auth.py:246`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/database.py:165`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (17 places). (`backend/auth/dependencies.py:102`, `backend/routers/admin.py:34`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (assign, create, edit) are defined and enforced in 11 place(s). The frontend shows the member permissions. (`backend/routers/groups.py:61`, `backend/routers/groups.py:74`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/models.py:228`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/components/AdminDashboardModal.tsx:71`, `frontend/src/App.tsx:59`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:53`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:80`) |
| Ban and unban with a reason | Partial | Ban found; missing a reason. (`backend/routers/admin.py:2`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:157`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/auth/dependencies.py:97`, `backend/routers/admin.py:119`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/models.py:24`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`.env.example:4`) |
| README lists test account IDs and roles (no passwords) | Partial | README lists demo accounts, but also shows passwords (they belong only in the form and PDF). (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 15 Pass, 2 Fail, 3 Needs attention, 1 Notes (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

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
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 200 | 🔴 **Fail** |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x3, HTTP 404 x3 | Pass |
| RBAC | Admin calls the same routes | 2xx | 3 of 6 returned 2xx | Needs attention |
| RBAC | Ordinary user calls admin write routes (4, sentinel id, empty body) | 403 for every route | HTTP 403 x2, HTTP 404 x2 | Needs attention |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (4 routes) | 403 or 404 | HTTP 403 x3 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Protected page after signing out | login page | still shown for admin1, admin2, user1, user2, user3 | Needs attention |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Refresh token delivery:** A token in JavaScript-readable storage can be stolen by XSS; prefer an httpOnly cookie.
- **Old refresh token replayed after use:** The old refresh token still works, so a stolen token could be reused (no rotation).
- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).
- **Ordinary user calls admin write routes (4, sentinel id, empty body):** 2 route(s) answered 404/422 before the role check, so the role guard may run after validation.

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/overview` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2320353/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).](screenshots/2320353/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2320353/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2320353/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 200) | Allowed (HTTP 200) |
| Member A | edit only (no create, no delete) | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Member B | create only (no edit, no delete) | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Member C | no create, edit or delete | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |
| Not a member | none | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Allowed (HTTP 200) |

**Result:** inconclusive. The API gave no way to set different permissions for members, or the item route is not group-specific.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** 40 routes were called with each signed-in account (published schema). **5** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/admin/overview` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/users` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/ban` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/role` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/audit-logs` | user1, user2, user3 | admin1, admin2 |

- **Group permissions:** members with different permissions received the same access (new labelled test users).
- **Code review:** roles in code: admin, user, security_officer; role-based checks found in 7 place(s).

![admin1 view of /](screenshots/2320353/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2320353/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 2; tokens, passwords and email addresses removed).](screenshots/2320353/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 2; tokens, passwords and email addresses removed).*

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 2 of 2; tokens, passwords and email addresses removed).](screenshots/2320353/issue_api_2.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 2 of 2; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Old refresh token replayed after use:** HTTP 200. The old refresh token still works, so a stolen token could be reused (no rotation).
- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **README lists test account IDs and roles (no passwords)** - List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

### Folder and Codebase Structure Review

Scan of the final repository (80 tracked files, 17 backend source files, 19 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 10 backend files, and the frontend is React with 19 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `api/`, `routers/`, `services/`.
- Frontend has: `components/`, `services/`, `types/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| Low | Documentation | The README does not describe: environment variables, live URLs. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |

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
