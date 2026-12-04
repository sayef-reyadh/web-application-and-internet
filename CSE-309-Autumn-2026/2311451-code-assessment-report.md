# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2311451 |
| **Name** | Md. Ataur Rahman |
| **Section** | Section 5 |
| **Project (repository name)** | union-parishad-digital-service-upds |
| **Total marks out of 40** | **37.75** |
| **Repository** | [https://github.com/ataur451/union-parishad-digital-service-upds](https://github.com/ataur451/union-parishad-digital-service-upds) |
| **Frontend** | [https://union-parishad-digital-service-upds.vercel.app/](https://union-parishad-digital-service-upds.vercel.app/) |
| **API documentation** | [https://union-parishad-digital-service-upds-2.onrender.com/docs](https://union-parishad-digital-service-upds-2.onrender.com/docs) |
| **Reviewed commit** | [abd0102](https://github.com/ataur451/union-parishad-digital-service-upds/commit/abd01023fffbc4f18397ca2c9bec18148ecc891e) |

## Marks Overview

Your total is **37.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8.5 | $\color{red}{\textbf{-1.5}}$ |
| Authentication and JWT | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **28.25** | $\color{red}{\textbf{-1.75}}$ |
| **Code defense viva (out of 10)** (original 4, grace +2) | **10** | **6** | $\color{red}{\textbf{-4}}$ |
| Grace marks added to the final project | - | +3.5 | - |
| **Total final project** | **40** | **37.75** | $\color{red}{\textbf{-2.25}}$ |

Grace marks: **+3.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 37.75 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 8.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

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
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys). See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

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

FastAPI backend (15 Python files, 4 module groups); frontend with 14 source files; frontend folders: layouts, pages, services, types.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, password storage and login, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Refresh tokens:** Live: refresh token returned in the JSON body (stored by JavaScript). Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Require production secrets from environment variables (no fallback keys).

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- Both submitted admin accounts reached the admin endpoint; all three submitted user accounts were denied.
- All five accounts logged in, and altered JWT signatures were rejected.
- Each submitted user's application list contained no records outside that user's observed ownership or group scope. A distinct cross-user ownership comparison and group write-permission checks remain unverified.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/applications, /api/groups) and then cleaned up where a delete route existed.
- **Ownership issue:** a second ordinary user could edit a record created by another user on `/api/applications`. Check ownership on the server before every update and delete.
- **Ownership issue:** a second ordinary user could delete a record created by another user on `/api/applications`. Check ownership on the server before every update and delete.
- **Ownership issue:** a second ordinary user could edit a record created by another user on `/api/groups`. Check ownership on the server before every update and delete.
- **Ownership issue:** a second ordinary user could delete a record created by another user on `/api/groups`. Check ownership on the server before every update and delete.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/applications` | HTTP 201 | not run | HTTP 404 | HTTP 404 | 200, 200 |
| `/api/groups` | HTTP 201 | not run | HTTP 404 | HTTP 404 | 200, 200 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2311451/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2311451/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2311451/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- On `/api/applications` another user could change or delete a record they do not own. Check ownership on every update and delete.
- On `/api/groups` another user could change or delete a record they do not own. Check ownership on every update and delete.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 23 Available, 3 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/core/security.py:10`, `backend/core/security.py:29`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/core/security.py:10`, `backend/core/security.py:29`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/core/security.py:24`, `backend/core/security.py:33`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/core/security.py:7`, `backend/core/security.py:71`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/core/security.py:26`) |
| Token contains the user id and role | Available | Live token claims: email, exp, role, sid, sub, type, user_id. (`backend/core/security.py:7`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/core/security.py:86`, `backend/core/security.py:9`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh token returned in the JSON body (stored by JavaScript). (`backend/models.py:42`, `backend/routers/auth.py:50`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/core/security.py:154`, `backend/routers/admin.py:332`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/routers/auth.py:166`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/core/security.py:59`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (33 places). (`backend/core/security.py:161`, `backend/core/security.py:163`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/routers/groups.py:30`, `backend/routers/groups.py:80`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/routers/applications.py:102`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:30`, `frontend/src/App.tsx:40`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:158`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:181`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routers/admin.py:14`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:284`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/routers/admin.py:144`, `backend/routers/admin.py:148`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/schemas.py:3`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:72`) |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Partial | A hosted SQL driver is configured. A .db file is also committed (backend/applications.db). (`backend/database.py:10`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 21 Pass, 1 Needs attention (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 14.9 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: email, exp, role, sid, sub, type, user_id | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh token delivery | httpOnly cookie or hashed server-side token | refresh token returned in the JSON body (stored by JavaScript) | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 39 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (5) | 403 for every route | HTTP 403 x5 | Pass |
| RBAC | Admin calls the same routes | 2xx | 5 of 5 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (11, sentinel id, empty body) | 403 for every route | HTTP 403 x11 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 200 x4 | 🔴 **Fail** |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Refresh token delivery:** A token in JavaScript-readable storage can be stolen by XSS; prefer an httpOnly cookie.

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, description |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2311451/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2311451/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2311451/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2311451/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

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

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2311451/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Another user edits or deletes a record they do not own (2 routes):** HTTP 200 x4. Add an ownership check to every update and delete route.
- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.
- 🔴 **Hosted database (not a SQLite file)** - Use a hosted Postgres database (Neon or Supabase) through `DATABASE_URL`; a SQLite file does not survive Vercel restarts.

### Folder and Codebase Structure Review

Scan of the final repository (66 tracked files, 12 backend source files, 13 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 6 backend files, and the frontend is React with 13 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `core/`, `routers/`.
- Frontend has: `layouts/`, `pages/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Repository | Committed database file: `backend/applications.db` and 2 more. | Remove it from Git (`git rm --cached`) and add it to `.gitignore`. Keep only source files and `.env.example` in the repository. |
| 🔴 Medium | Backend | `backend/routers/admin.py` has 643 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Frontend | `frontend/src/pages/ServicesPage.tsx` has 714 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Repository | Committed __pycache__/.pyc: `backend/routers/__pycache__/__init__.cpython-314.pyc` and 1 more. | Remove it from Git (`git rm --cached`) and add it to `.gitignore`. Keep only source files and `.env.example` in the repository. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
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
