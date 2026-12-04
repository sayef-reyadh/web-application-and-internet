# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2310106 |
| **Name** | Rubayet Rahman Rahad |
| **Section** | Section 5 |
| **Project (repository name)** | LinkUp |
| **Total marks out of 40** | **37.25** |
| **Repository** | [https://github.com/rubayetrahman1-gif/LinkUp](https://github.com/rubayetrahman1-gif/LinkUp) |
| **Frontend** | [https://link-up-jade-mu.vercel.app/](https://link-up-jade-mu.vercel.app/) |
| **API documentation** | [https://link-up-drab-tau.vercel.app/api/docs](https://link-up-drab-tau.vercel.app/api/docs) |

## Marks Overview

Your total is **37.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **29.25** | $\color{red}{\textbf{-0.75}}$ |
| **Code defense viva (out of 10)** (original 6, grace +2) | **10** | **8** | $\color{red}{\textbf{-2}}$ |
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
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend state handling exists; live coverage of loading, empty and error states is incomplete. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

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
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 1 | $\color{red}{\textbf{-1}}$ | Live test: members given different permissions still had the same access to group items. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +1 | - | Marks carried over from the earlier assessment. |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin routes and dashboard code exist; complete live filtering and detail workflows were not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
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

### Code defense viva: 8 out of 10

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
- **Authentication/JWT:** The assessed backend implements peppered password hashing, short-lived JWTs and refresh sessions. Four submitted accounts logged in during the API check.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and validation indicators are present.

## Findings

- 🔴 One submitted user login returned HTTP 401. Verify the demo account details.
- 🔴 Complete job and employer-team workflows, cross-user ownership mutations and live session revocation remain unverified. Exercise them with distinct demo accounts.
- 🔴 **Group access types (create, edit, delete combinations):** Live test: members given different permissions still had the same access to group items. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- Both submitted admin accounts reached the selected admin endpoint; both verified ordinary-user accounts were denied.
- The revised overall mark is provisional while the remaining live workflows are checked.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/jobs, /api/teams) and then cleaned up where a delete route existed.
- Access token still accepted after logout (admin1, admin2).

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. Signing in with the submitted user 2 demo account was rejected by the deployed API (HTTP 401).**

![Signing in with the submitted user 2 demo account was rejected by the deployed API (HTTP 401).](screenshots/2310106/login_problem.png)

- **API call / response:** `POST /api/auth/login` returned HTTP 401 with body `{"detail":"Invalid email or password"}`.
- **What failed:** Signing in with the submitted user 2 demo account was rejected by the deployed API (HTTP 401).
- **Why it could not be assessed further:** The other 4 submitted account(s) did sign in, so testing continued with them; this account's role could not be verified. Confirm the demo credentials are correct for the deployed database (or reset them) and resubmit for reassessment.
- **Demo video:** A demo video link was submitted, but it is a no-marks item and cannot substitute for live testing of the deployed system.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Login Combinations Retried

- **Submitted accounts retried:** each failing account was retried with the ID as submitted, trimmed, lower-cased, email-only and local-part forms, the password with labels or quotes removed, and with the ID and password fields swapped.
  - user2: rejected in every combination (HTTP 401).
- **Extra accounts listed in the form:** 1 tried, 1 signed in.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user account was registered through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) and then tested in a real browser. The test account stays in your database; you may delete it.

- **Sign-up:** worked (`POST /api/auth/register` returned HTTP 201).
- **Sign-in with the new account:** worked.
- **Pages opened as the new user:** 7; server errors on: none; visible error text on: none.
- **Admin route as an ordinary user:** no admin link visible to the ordinary user.
- **Logout:** clicked, then the protected page was still shown.

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2310106/signup_result.png)

**Signed in as the newly registered ordinary user.**

![Signed in as the newly registered ordinary user.](screenshots/2310106/signup_dashboard.png)

### Corrected Credentials After Your Email (2 Dec 2026)

You emailed that the user2 ID and password in the original form were wrong and sent corrected values (you also changed the live password to match). Both the faculty record and the student form now hold the corrected values.

- **Retest:** all five demo accounts, including user2, now sign in through the deployed frontend in a real browser.
- **API checks:** creating, reading, updating and deleting a job and a team worked; another user was refused when trying to edit or delete them (HTTP 403). My labelled test records were deleted afterwards.
- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Worked (HTTP 201) | A new user can register and sign in. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 19 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 37 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/jobs` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |
| `/api/teams` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2310106/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2310106/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2310106/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2310106/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- After sign-out, clear the stored token and redirect protected pages to the login page.
- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 24 Available, 2 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/security.py:1`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/security.py:1`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/routers/auth.py:146`, `backend/routers/auth.py:153`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/dependencies.py:1`, `backend/security.py:2`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/security.py:41`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sub. (`backend/dependencies.py:1`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/security.py:69`, `backend/dependencies.py:3`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`backend/routers/auth.py:287`, `backend/routers/auth.py:388`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/models.py:298`, `backend/rbac.py:21`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/routers/auth.py:401`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/models.py:48`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (16 places). (`backend/dependencies.py:58`, `backend/rbac.py:90`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | A role-to-permission matrix is defined and enforced through permission checks in 40 place(s) (roles hold different action combinations). The frontend shows the member permissions. (`backend/routers/teams.py:69`, `backend/routers/teams.py:174`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/routers/teams.py:369`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:22`, `frontend/src/App.tsx:37`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/routers/admin.py:37`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/routers/admin.py:283`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/routers/admin.py:22`) |
| Role change | Available | Admin role change found. (`backend/routers/admin.py:595`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/routers/admin.py:490`, `backend/routers/admin.py:509`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/main.py:68`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/requirements.txt:4`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 21 Pass, 1 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 12 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (7, sentinel id, empty body) | 403 for every route | HTTP 403 x7 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x4 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to / | Pass |
| Browser | Protected page after signing out | login page | still shown for admin1, admin2, user1, user2, user3 | Needs attention |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/dashboard/overview` | HTTP 200 | HTTP 403 | application/json; fields: action |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 422; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** redirected to /.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2310106/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/dashboard/overview` without a token: HTTP 401 (denied).](screenshots/2310106/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/dashboard/overview` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2310106/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).](screenshots/2310106/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 200) | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member B | create only (no edit, no delete) | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Not a member | none | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |

**Result:** inconclusive. The API gave no way to set different permissions for members, or the item route is not group-specific.

### Role Access Test (Live)

The app has several roles, so one labelled test user was created for each role (they stay in your database and can be deleted) and every role tried to create, edit and delete a record on the main resources.

**`/api/jobs`**

| Role | Create | Edit | Delete |
|---|---|---|---|
| admin | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| job_seeker | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) |
| employer | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 200) |

**Result:** roles received different access.

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (107 tracked files, 18 backend source files, 38 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 13 backend files, and the frontend is React with 38 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- Frontend has: `components/`, `context/`, `pages/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/routers/admin.py` has 806 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 Medium | Backend | Route handlers talk to the database directly (145 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | `frontend/src/pages/employer/TeamWorkspace.tsx` has 605 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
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
