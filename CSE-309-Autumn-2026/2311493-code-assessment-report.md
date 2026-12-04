# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2311493 |
| **Name** | Imtia Amir Nisha |
| **Section** | Section 5 |
| **Project (repository name)** | LibTrack |
| **Total marks out of 40** | **36** |
| **Repository** | [https://github.com/2311493-imtia/LibTrack](https://github.com/2311493-imtia/LibTrack) |
| **Frontend** | [https://libtrack-n.vercel.app/](https://libtrack-n.vercel.app/) |
| **API documentation** | [https://libtrack-n.vercel.app/api/docs](https://libtrack-n.vercel.app/api/docs) |
| **Reviewed commit** | [1a53c67](https://github.com/2311493-imtia/LibTrack/commit/1a53c67ac00e72aec033cd92af45c638ed897d44) |

## Marks Overview

Your total is **36 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **29** | $\color{red}{\textbf{-1}}$ |
| **Code defense viva (out of 10)** (original 5, grace +2) | **10** | **7** | $\color{red}{\textbf{-3}}$ |
| **Total final project** | **40** | **36** | $\color{red}{\textbf{-4}}$ |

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

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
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
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend sources use 1 organizational folders (components). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

### Code defense viva: 7 out of 10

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

FastAPI backend (45 Python files, 4 module groups); frontend with 20 source files; frontend folders: components.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Frontend organization:** Frontend sources use 1 organizational folders (components). Organize frontend code into components, services, types and pages/utilities.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Organize frontend code into components, services, types and pages/utilities.
- Show loading, empty, error and unauthorized states for every network-dependent screen.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/groups) and then cleaned up where a delete route existed.
- Creating a record on `/api/books` returned HTTP 500 (server error). Validate input and handle database errors.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/signup` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was blocked.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2311493/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2311493/signup_dashboard.png)

### Retest After Your Email (2 Dec 2026)

You emailed that book creation works in your deployed LibTrack app. I retested it again in a real browser as an ordinary demo user and through the API.

- **Add Book form:** submitting it sent `POST /api/books`, which returned HTTP 201, and the new book appeared in the Book List (screenshot below). The same worked for the admin demo account.
- **Persistence:** the record could be read back by ID and then deleted (HTTP 204). All my labelled test books were removed afterwards.
- **Result:** your claim is confirmed. Book creation works, so the earlier report of a failure was wrong for normal use.
- **What caused the earlier HTTP 500:** a direct API test that left out the optional fields (publisher, published year, available copies). The API crashed with "Internal server error" instead of treating them as empty or returning a validation error (HTTP 422). Please give those fields default values so direct API calls cannot crash the server.
- **Marks:** this retest confirms the book-creation workflow; no mark was lowered because of the earlier 500.

**Book List after creating a book with the Add Book form (labelled test records, since deleted).**

![Book List after creating a book with the Add Book form (labelled test records, since deleted).](screenshots/2311493/retest_book_created.png)

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 1 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 16 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/books` | HTTP 500 | not run | not run | no delete route | not tested |
| `/api/groups` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 404, 404 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2311493/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2311493/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2311493/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- Creating on `/api/books` crashed (HTTP 500). Treat missing optional fields as empty and return 422 for invalid input.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 27 Available, 0 Partial, 0 Not available (27 items).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/core/audit.py:8`, `backend/core/audit.py:37`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/core/audit.py:8`, `backend/core/audit.py:37`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/core/audit.py:7`, `backend/core/config.py:10`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/core/deps.py:14`, `backend/core/security.py:9`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. |
| Token contains the user id and role | Available | Live token claims: exp, iat, iss, jti, role, sid, sub, type. (`backend/core/deps.py:14`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/core/security.py:116`, `backend/core/auth_cookies.py:53`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: libtrack_refresh: HttpOnly, Secure. (`backend/core/auth_cookies.py:32`, `backend/core/auth_cookies.py:42`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/core/db_guards.py:106`, `backend/core/security.py:83`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/core/sessions.py:120`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/models/user.py:39`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (37 places). (`backend/core/deps.py:72`, `backend/core/group_access.py:29`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (assign, create, delete, edit, view) are defined and enforced in 16 place(s). The frontend shows the member permissions. (`backend/core/group_access.py:51`, `backend/core/group_access.py:120`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/core/group_access.py:6`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:206`, `frontend/src/App.tsx:85`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:143`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:170`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routers/admin.py:5`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:271`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/models/user.py:57`, `backend/routers/admin.py:5`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/core/client_ip.py:106`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:108`) |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:4`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 21 Pass, 1 Fail (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, iss, jti, role, sid, sub, type | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | libtrack_refresh: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (11, sentinel id, empty body) | 403 for every route | HTTP 403 x11 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 404 x2 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, owner_email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2311493/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2311493/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2311493/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2311493/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | HTTP 500 | Not tested | Not tested | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Not tested | Not tested | Not tested |
| Member B | create only (no edit, no delete) | HTTP 500 | Not tested | Not tested | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Not tested | Not tested | Not tested |
| Not a member | none | Denied (HTTP 404) | Not tested | Not tested | Not tested |

**Result:** inconclusive. The group item route did not accept the test data, so the actions could not be compared.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `click:👥
Groups`.
- **Different screens for different accounts:** `/` (different buttons); `click:👥
Groups` (different buttons).
- **API:** 35 routes were called with each signed-in account (published schema). **16** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/admin/stats` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/users` | user1, user2, user3 | admin1, admin2 |
| `GET /api/admin/users/{user_id}` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/ban` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/{user_id}/unban` | user1, user2, user3 | admin1, admin2 |
| `POST /api/admin/users/bulk` | user1, user2, user3 | admin1, admin2 |

- **Group permissions:** members with different permissions received the same access (new labelled test users).
- **Code review:** roles in code: admin, user, ck_users_role; role-based checks found in 31 place(s).

![admin1 view of /](screenshots/2311493/hand_ui_admin1_1.png)

![user1 view of /](screenshots/2311493/hand_ui_user1_1.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2311493/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

### Folder and Codebase Structure Review

Scan of the final repository (132 tracked files, 35 backend source files, 19 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 22 backend files, and the frontend is React with 19 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `core/`, `models/`, `routers/`, `schemas/`.
- Frontend has: `components/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | `backend/routers/admin.py` has 532 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | Route handlers talk to the database directly (85 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |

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
