# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2111584 |
| **Name** | Al Mahmud Shafin |
| **Section** | Section 6 |
| **Project (repository name)** | 2111584-TutorInn |
| **Total marks out of 40** | **37.75** |
| **Repository** | [https://github.com/almahmudshafin20/2111584-TutorInn](https://github.com/almahmudshafin20/2111584-TutorInn) |
| **Frontend** | [https://2111584-tutorinn.vercel.app](https://2111584-tutorinn.vercel.app) |
| **API documentation** | [https://2111584-tutorinn.vercel.app/api/docs](https://2111584-tutorinn.vercel.app/api/docs) |
| **Reviewed commit** | [637f461](https://github.com/almahmudshafin20/2111584-TutorInn/commit/637f46175e2f693465ad2283517c41f270aee884) |

## Marks Overview

Your total is **37.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8 | $\color{red}{\textbf{-2}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| **Implementation (out of 30)** | **30** | **27.75** | $\color{red}{\textbf{-2.25}}$ |
| **Code defense viva (out of 10)** (original 8, grace +2) | **10** | **10** | - |
| **Total final project** | **40** | **37.75** | $\color{red}{\textbf{-2.25}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 8 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1 | $\color{red}{\textbf{-1}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: tutorinn_refresh: HttpOnly, Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Rotation or revocation logic found. Logout invalidates the session on the server. Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.5 | - | Marks carried over from the earlier assessment. |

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
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The assessed code has a very large backend module (2026 lines). Keep modules small enough to review. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 10 out of 10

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

FastAPI backend (43 Python files, 4 module groups); frontend with 59 source files; frontend folders: api, components, context, hooks, layouts, pages, types.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Maintainability:** The assessed code has a very large backend module (2026 lines). Keep modules small enough to review.
- 🔴 **Refresh tokens:** Live: tutorinn_refresh: HttpOnly, Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Rotation or revocation logic found. Logout invalidates the session on the server. Rotate the refresh token on every use, reject a reused token and revoke it on logout.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- Rotate the refresh token on every use, reject a reused token and revoke it on logout.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 0 of 6 routes accepted a new record | Creating with valid data should return 201. |
| Pages opened after sign-in | 27 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/me/deletion-request` | HTTP 400 | not run | not run | no delete route | not tested |
| `/api/former-user/retained-content` | HTTP 400 | not run | not run | no delete route | not tested |
| `/api/former-user/content-removal-requests` | HTTP 422 | not run | not run | no delete route | not tested |
| `/api/requests` | HTTP 403 | not run | not run | no delete route | not tested |
| `/api/students` | HTTP 403 | not run | not run | no delete route | not tested |
| `/api/tutors` | HTTP 403 | not run | not run | no delete route | not tested |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2111584/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2111584/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2111584/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2111584/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- `/api/me/deletion-request` rejected generic test data (HTTP 400). Document the required fields in the API docs and make optional fields truly optional.
- `/api/former-user/retained-content` rejected generic test data (HTTP 400). Document the required fields in the API docs and make optional fields truly optional.
- `/api/former-user/content-removal-requests` rejected generic test data (HTTP 422). Document the required fields in the API docs and make optional fields truly optional.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 24 Available, 3 Partial, 0 Not available (27 items).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/auth.py:11`, `backend/app/auth.py:12`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/auth.py:11`, `backend/app/auth.py:12`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/auth.py:68`, `backend/app/auth.py:71`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/auth.py:10`, `backend/app/auth.py:138`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. |
| Token contains the user id and role | Available | Live token claims: aud, exp, iat, iss, jti, role, sid, sub. (`backend/app/auth.py:10`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/auth.py:144`, `backend/app/auth.py:14`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: tutorinn_refresh: HttpOnly, Secure. (`backend/app/routers/auth.py:51`, `backend/app/routers/auth.py:62`) |
| Refresh-token rotation or revocation | Available | Rotation or revocation logic found. (`backend/app/auth.py:136`, `backend/app/auth.py:150`) |
| Logout really invalidates the session | Available | Logout invalidates the session on the server. (`backend/app/routers/auth.py:337`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/auth.py:325`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (40 places). (`backend/app/auth.py:316`, `backend/app/routers/account.py:10`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (assign, create, edit) are defined and enforced in 13 place(s). The frontend shows the member permissions. (`backend/app/routers/groups.py:12`, `backend/app/routers/groups.py:78`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/routers/groups.py:111`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:25`, `frontend/src/components/CurrentRoleSelector.tsx:6`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/overview`. Details were not confirmed. |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/routers/admin.py:155`) |
| Ban and unban with a reason | Partial | Ban found; missing unban. (`backend/app/routers/admin.py:130`) |
| Role change | Partial | Not clearly found in the code scan, but the live API has `POST /api/admin/users/{account_id}/admin-role`. Details were not confirmed. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/crud.py:216`, `backend/app/notifications.py:32`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/crud.py:40`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/app/main.py:32`) |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`AGENTS.md:11`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 16 Pass, 4 Notes (20 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: aud, exp, iat, iss, jti, role, sid, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | tutorinn_refresh: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 13 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 403 (needs a CSRF request header) | Note |
| JWT | Logout call | 2xx | HTTP 403 (needs a CSRF request header) | Note |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (12) | 403 for every route | HTTP 403 x12 | Pass |
| RBAC | Admin calls the same routes | 2xx | 12 of 12 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (12, sentinel id, empty body) | 403 for every route | HTTP 403 x12 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | the page rendered for the ordinary user | Needs attention |

**What these results mean**

- **Refresh endpoint issues a new access token:** The endpoint requires an app-specific request header that a generic test cannot send, so this was not exercised live.
- **Logout call:** The endpoint requires an app-specific request header that a generic test cannot send, so this was not exercised live.
- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/overview` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 422; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, owner_email |

**Ordinary user opening the admin page in the browser:** the page rendered for the ordinary user.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2111584/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/auth/admin/check` without a token: HTTP 401 (denied).](screenshots/2111584/rbac_denied_api.png)

*Browser request to the protected API route `/api/auth/admin/check` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2111584/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the page rendered for the ordinary user (account details masked).](screenshots/2111584/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the page rendered for the ordinary user (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member B | create only (no edit, no delete) | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member C | no create, edit or delete | Not tested | Not tested | Not tested | Not tested |
| Not a member | none | Not tested | Not tested | Not tested | Not tested |

**Result:** inconclusive. The API gave no way to set different permissions for members, or the item route is not group-specific.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `/groups`.
- **API:** 90 routes were called with each signed-in account (published schema). **60** gave different access to different accounts, **8** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `PUT /api/me/profile/student` | admin1, admin2, user1 | user2, user3 |
| `PUT /api/me/profile/tutor` | admin1, admin2, user2, user3 | user1 |
| `POST /api/requests` | admin1, admin2, user1 | user2, user3 |
| `PUT /api/requests/{request_id}` | admin1, admin2, user1 | user2, user3 |
| `DELETE /api/requests/{request_id}` | admin1, admin2, user1 | user2, user3 |
| `GET /api/requests/{request_id}/responses` | admin1, admin2, user1 | user2, user3 |

- **Group permissions:** members with different permissions received the same access (submitted demo accounts).
- **Code review:** roles in code: student, tutor, admin, active; role-based checks found in 60 place(s).

![admin1 view of /](screenshots/2111584/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2111584/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Partly done or weak**

- 🔴 **Overview statistics** - Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - Add an admin-only role change endpoint with the self-change safety rule.

### Folder and Codebase Structure Review

Scan of the final repository (231 tracked files, 26 backend source files, 59 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 38 backend files, and the frontend is React with 59 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- Frontend has: `api/`, `components/`, `context/`, `hooks/`, `layouts/`, `pages/`, `types/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/app/routers/admin.py` has 2027 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |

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
