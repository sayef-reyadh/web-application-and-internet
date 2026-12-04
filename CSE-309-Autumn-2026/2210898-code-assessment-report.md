# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2210898 |
| **Name** | Md. Zihad Alom |
| **Section** | Section 5 |
| **Project (repository name)** | roomfix |
| **Total marks out of 40** | **31** |
| **Repository** | [https://github.com/zihadsoft/roomfix](https://github.com/zihadsoft/roomfix) |
| **Frontend** | [https://roomfix-backend.vercel.app](https://roomfix-backend.vercel.app) |
| **API documentation** | [https://roomfix-backend.vercel.app/api/docs](https://roomfix-backend.vercel.app/api/docs) |
| **Reviewed commit** | [22d2951](https://github.com/zihadsoft/roomfix/commit/22d295187a8b9df6764c1c4c5efd3eb91ebd0454) |

## Marks Overview

Your total is **31 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 2.5 | $\color{red}{\textbf{-2.5}}$ |
| RBAC and group permissions | 5 | 4 | $\color{red}{\textbf{-1}}$ |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 3.75 | $\color{red}{\textbf{-1.25}}$ |
| **Implementation (out of 30)** | **30** | **24.5** | $\color{red}{\textbf{-5.5}}$ |
| **Code defense viva (out of 10)** (original 5, grace +1.5) | **10** | **6.5** | $\color{red}{\textbf{-3.5}}$ |
| **Total final project** | **40** | **31** | $\color{red}{\textbf{-9}}$ |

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

### Authentication and JWT: 2.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | No refresh-token flow found. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | No refresh flow, so nothing to rotate or revoke. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.5 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 4 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Admin-only access is checked on the server (4 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys). See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.75 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 3.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Backend responsibilities use 2 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Frontend sources use 0 organizational folders (none). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 6.5 out of 10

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

FastAPI backend (4 Python files, 2 module groups); frontend with 3 source files.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, server-side role checks, admin safeguards, frontend/backend separation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Admin features:** Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Backend module structure:** Backend responsibilities use 2 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Frontend organization:** Frontend sources use 0 organizational folders (none). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** No refresh-token flow found. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** No refresh flow, so nothing to rotate or revoke. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Admin role enforced on the server:** Admin-only access is checked on the server (4 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403.
- 🔴 **Group owner and nonmember isolation:** Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 1 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- All five submitted accounts logged in; the selected admin endpoint accepted one admin account and denied all three user accounts. The other account submitted as an admin was denied, and its actual role was not verified.
- The resident view loaded its maintenance request list and request form. Ownership and group permission mutations have not been independently verified.
- The existing mark remains provisional while the rubric-based component reassessment is completed.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/requests, /api/rooms) and then cleaned up where a delete route existed.
- Access token still accepted after logout (admin1, admin2).

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 11 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/rooms` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |
| `/api/requests` | HTTP 201 | not run | not run | HTTP 403 | 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2210898/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2210898/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2210898/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 14 Available, 5 Partial, 8 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; httpOnly refresh cookie or hashed server-side refresh token; Refresh-token rotation or revocation; Logout really invalidates the session; Overview statistics; Users list with search, filters and pagination; Ban and unban with a reason; Role change.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth.py:5`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth.py:5`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth.py:4`, `backend/auth.py:28`) |
| Short access-token lifetime (15 minutes or less) | Partial | Live token lifetime: 30 minutes (requirement: 15 or less). (`backend/auth.py:9`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sub. (`backend/auth.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/auth.py:31`, `backend/auth.py:18`) |
| httpOnly refresh cookie or hashed server-side refresh token | 🔴 **Not available** | No refresh-token flow found. |
| Refresh-token rotation or revocation | 🔴 **Not available** | No refresh flow, so nothing to rotate or revoke. |
| Logout really invalidates the session | 🔴 **Not available** | No logout route found (a client-side clear is not a real logout). |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/main.py:210`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (4 places). (`backend/main.py:211`, `backend/main.py:217`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: the roles hold different create, edit and delete combinations on the same resources. (`backend/main.py:211`, `backend/main.py:217`) |
| Only the owner can delete, rename or manage members | Partial | Owner-only delete/rename/manage-members rules not clearly found. |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:66`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | 🔴 **Not available** | No admin users list found. |
| Ban and unban with a reason | 🔴 **Not available** | No admin ban/unban found. |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/main.py:690`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/main.py:317`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/database.py:7`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 12 Pass, 4 Fail, 1 Needs attention (17 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 30.0 minutes | 🔴 **Fail** |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint | a refresh route | no refresh route in the API docs | 🔴 **Fail** |
| JWT | Logout endpoint | a logout route | no logout route in the API docs | 🔴 **Fail** |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (2) | 403 for every route | HTTP 403 x2 | Pass |
| RBAC | Admin calls the same routes | 2xx | 2 of 2 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (2, sentinel id, empty body) | 403 for every route | HTTP 403 x1, HTTP 422 x1 | Needs attention |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (1 routes) | 403 or 404 | HTTP 403 x1 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Protected page after signing out | login page | login required | Pass |

**What these results mean**

- **Access-token lifetime (decoded, no secret needed):** Signing algorithm: HS256.
- **Ordinary user calls admin write routes (2, sentinel id, empty body):** 1 route(s) answered 404/422 before the role check, so the role guard may run after validation.

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2210898/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin` without a token: HTTP 401 (denied).](screenshots/2210898/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2210898/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2210898/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Role Access Test (Live)

The app has several roles, so one labelled test user was created for each role (they stay in your database and can be deleted) and every role tried to create, edit and delete a record on the main resources.

**`/api/requests`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Denied (HTTP 403) | Not tested | Allowed (HTTP 200) |
| moderator | Denied (HTTP 403) | Not tested | Denied (HTTP 403) |
| resident | Allowed (HTTP 201) | Not tested | Denied (HTTP 403) |
| maintenance_staff | Denied (HTTP 403) | Not tested | Denied (HTTP 403) |

**Result:** roles received different access, and at least one role can do some of create, edit and delete but not all.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2210898/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Logout endpoint:** no logout route in the API docs. 
- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - not available. Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - not available. Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Logout really invalidates the session** - not available. On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Users list with search, filters and pagination** - not available. Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - not available. Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Only the owner can delete, rename or manage members** - Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (34 tracked files, 4 backend source files, 2 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 1 backend files, and the frontend is React with 2 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/main.py` has 823 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 High | Frontend | `frontend/src/App.tsx` has 1129 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
| Low | Repository | Loose files at the repository root: `SUBMISSION_NOTES.txt`, `UPGRADE_STATUS.md`. | Keep the root for README, license, config files and the top-level folders. Put reports, screenshots and notes in `docs/`. |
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
