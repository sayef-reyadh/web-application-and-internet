# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2220955 |
| **Name** | Zahidul Hasan Sourov |
| **Section** | Section 6 |
| **Project (repository name)** | Farmer-to-consumer-agricultural-marketplace |
| **Total marks out of 40** | **37.25** |
| **Repository** | [https://github.com/zahidulhasan12/Farmer-to-consumer-agricultural-marketplace](https://github.com/zahidulhasan12/Farmer-to-consumer-agricultural-marketplace) |
| **Frontend** | [https://2220955.vercel.app](https://2220955.vercel.app) |
| **API documentation** | [https://2220955.vercel.app/api/docs](https://2220955.vercel.app/api/docs) |

## Marks Overview

Your total is **37.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.25 | $\color{red}{\textbf{-0.75}}$ |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4 | $\color{red}{\textbf{-1}}$ |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **27.25** | $\color{red}{\textbf{-2.75}}$ |
| **Code defense viva (out of 10)** (original 10, already at the maximum) | **10** | **10** | - |
| **Total final project** | **40** | **37.25** | $\color{red}{\textbf{-2.75}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading and error controls are present; complete live-state verification remains pending. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 4.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin statistics and user-management code exist; complete live dashboard filters and details were not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin safeguards are implemented; the full action and ban matrix was not tested live. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | No secrets found, but there is no .env.example listing the required variables.. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Code quality and organization: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The code is organized and named descriptively, but authorization rules are inconsistent across services. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Not fully demonstrated in the reviewed evidence. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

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

The repository and submitted live URLs were checked for the features described in the final guidelines.

- **Repository/live evidence:** The submitted frontend URL responded.; Repository contains identifiable authentication, token and password/session implementation areas.
- **Authentication/JWT:** Repository contains identifiable authentication, token and password/session implementation areas.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and validation indicators are present.

## Findings

- 🔴 The submitted API/docs URL did not provide a reliable live response.
- 🔴 A signed-in nonmember received HTTP 200 when requesting another user's group details. The assessed `get_group_details` service returns group and member details without first requiring group membership or an authorized administrator role. Check authorization before returning the group.
- 🔴 Group permission labels are defined, but the reviewed product routes do not enforce those group permissions. Apply create/edit/assign checks on the server.
- 🔴 The repository includes a fallback signing secret and publishes demo-account passwords in its README. Require a production secret through environment configuration, remove the published passwords and rotate the affected demo credentials.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** Live: refresh_token: HttpOnly, not Secure. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- A group member and a distinct non-admin nonmember both received HTTP 200 for the same group-detail endpoint. The member list did not include the second account.
- The overall mark has been recalculated provisionally using the rubric and available evidence. Complete marketplace, group-write and session-revocation workflows remain unverified.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/groups, /api/products, /api/v1/groups, /api/v1/products) and then cleaned up where a delete route existed.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/v1/auth/signup` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 1; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** control not found.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2220955/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2220955/signup_dashboard.png)

### Retest After Your Email (2 Dec 2026)

You emailed that you fixed the group access check, the group deletion error and the leftover test records. I retested each one on https://2220955.vercel.app.

- **Group access security:** fixed. A second ordinary user opening another user's group is now refused (HTTP 403) on both `/api/groups` and `/api/v1/groups`; before it returned HTTP 200.
- **Group deletion error:** fixed. The owner can delete a group (HTTP 204) and the group is then gone (HTTP 404); before it returned HTTP 500.
- **Test records:** fixed. No record labelled "E2E-AUDIT test record" remains in the group or product lists, for the admin or the user account. My new test records from this retest were deleted too.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 4 of 4 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 15 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/v1/products` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/api/products` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/api/v1/groups` | HTTP 201 | HTTP 200 | not run | HTTP 204 then 404 | 403 |
| `/api/groups` | HTTP 201 | HTTP 200 | not run | HTTP 204 then 404 | 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2220955/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2220955/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2220955/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 20 Available, 5 Partial, 2 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; No localhost URLs in the frontend.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/auth/service.py:1`, `backend/app/auth/service.py:7`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/auth/service.py:1`, `backend/app/auth/service.py:7`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/auth/service.py:6`, `backend/app/auth/service.py:66`) |
| Short access-token lifetime (15 minutes or less) | Partial | Live token lifetime: 30 minutes (requirement: 15 or less). (`backend/app/auth/service.py:139`) |
| Token contains the user id and role | Available | Live token claims: email, exp, iat, name, role, sub. (`backend/app/auth/service.py:6`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/auth/service.py:70`, `backend/app/auth/dependencies.py:5`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: refresh_token: HttpOnly, not Secure. (`backend/app/auth/router.py:25`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/app/admin/service.py:107`, `backend/app/admin/service.py:109`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/auth/router.py:93`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/admin/router.py:63`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (13 places). (`backend/app/admin/service.py:32`, `backend/app/admin/service.py:101`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: the roles hold different create, edit and delete combinations on the same resources. (`backend/app/groups/service.py:69`, `backend/app/groups/service.py:78`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/products/router.py:101`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/components/AdminDashboard.tsx:271`, `frontend/src/App.tsx:174`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/admin/router.py:28`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/admin/router.py:37`) |
| Ban and unban with a reason | Partial | Ban found; missing a reason. (`backend/app/admin/router.py:10`) |
| Role change | Available | Admin role change found. (`backend/app/admin/router.py:74`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/admin/service.py:89`, `backend/app/admin/service.py:97`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/admin/models.py:14`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:63`) |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | 🔴 **Not available** | Hard-coded localhost URL in the frontend source (1). |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/app/config.py:1`) |
| README lists test account IDs and roles (no passwords) | Partial | README lists demo accounts, but also shows passwords (they belong only in the form and PDF). (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 17 Pass, 2 Fail, 1 Needs attention, 1 Notes (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 30.0 minutes | 🔴 **Fail** |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: email, exp, iat, name, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, not Secure | Needs attention |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (4, sentinel id, empty body) | 403 for every route | HTTP 403 x4 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (4 routes) | 403 or 404 | HTTP 403 x6 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Access-token lifetime (decoded, no secret needed):** Signing algorithm: HS256.
- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/v1/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2220955/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).](screenshots/2220955/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2220955/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2220955/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group item route that the members could act on was found. The repository scan above is the only evidence for group permission combinations.

### Role Access Test (Live)

The app has several roles, so one labelled test user was created for each role (they stay in your database and can be deleted) and every role tried to create, edit and delete a record on the main resources.

**`/api/v1/products`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |
| FARMER | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) |
| CONSUMER | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |

**`/api/products`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) |
| FARMER | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) |
| CONSUMER | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |

**Result:** roles received different access, and at least one role can do some of create, edit and delete but not all.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2220955/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **No localhost URLs in the frontend** - not available. Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.
- 🔴 **README lists test account IDs and roles (no passwords)** - List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

### Folder and Codebase Structure Review

Scan of the final repository (84 tracked files, 31 backend source files, 20 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 14 backend files, and the frontend is React with 20 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is organised in 4 feature modules with their own router/service files.
- Frontend has: `components/`, `context/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Frontend | `frontend/src/components/AdminDashboard.tsx` has 626 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |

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
