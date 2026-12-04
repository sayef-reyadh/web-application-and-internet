# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2220229 |
| **Name** | Maksudul Kabir Vubon |
| **Section** | Section 6 |
| **Project (repository name)** | 2220229-S06-SeatNEat |
| **Total marks out of 40** | **35.75** |
| **Repository** | [https://github.com/2220229-art/2220229-S06-SeatNEat](https://github.com/2220229-art/2220229-S06-SeatNEat) |
| **Frontend** | [https://2220229-s06-seatneat.vercel.app/](https://2220229-s06-seatneat.vercel.app/) |
| **API documentation** | [https://2220229-s06-seatneat.vercel.app/api/docs](https://2220229-s06-seatneat.vercel.app/api/docs) |

## Marks Overview

Your total is **35.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **29** | $\color{red}{\textbf{-1}}$ |
| **Code defense viva (out of 10)** (original 4, grace +2) | **10** | **6** | $\color{red}{\textbf{-4}}$ |
| Grace marks added to the final project | - | +0.75 | - |
| **Total final project** | **40** | **35.75** | $\color{red}{\textbf{-4.25}}$ |

Grace marks: **+0.75** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 35.75 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Error and empty-state handling exists in the frontend; live state coverage remains incomplete. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck). |

### Authentication and JWT: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Live: sitneat_refresh: HttpOnly, not Secure. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | A default secret is hard-coded as a fallback (backend/app/config.py:6). The app should refuse to start without a real secret from the environment.. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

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

The corrected repository was reviewed directly. It has a modular FastAPI backend under `backend/app` and a separated frontend, with routers, models, services, security, access-control helpers and frontend components. The live frontend loaded and the Swagger API documentation opened successfully.

## What Was Confirmed

- Argon2 password hashing and a configurable password pepper are present.
- JWT access-token creation validates required claims and limits access-token lifetime to 15 minutes.
- Refresh sessions use a refresh cookie and server-side session records.
- Centralized access helpers enforce admin checks, ownership and group create/update/assign permissions.
- Admin protections include blocking an admin from banning another admin.
- The backend and frontend are separated into maintainable modules rather than one giant entry file.

## Findings and Future Scope

- 🔴 The original final form used a Vercel dashboard URL instead of the GitHub repository URL. The correct repository was supplied later by email; no submission correction deduction is applied.
- Keep the production deployment synchronized with the corrected repository and verify the final API/docs URL after each deployment.
- Replace development fallback secrets/pepper values with fail-fast production configuration where applicable.

## Final Feedback

The corrected repository is substantially stronger than the original first-pass submission indicated. The implementation demonstrates JWT, refresh-session handling, RBAC, group permissions, security controls, admin safeguards and a maintainable backend/frontend structure. Final implementation mark: **32.25/40**.

## Manual Browser Verification

- Manager login succeeded with the submitted account.
- The deployed management dashboard loaded reservations, date/status filters, Seats, Staff, Hours and rules, and Summary tabs.
- Groups, Profile and Admin routes loaded after authentication.
- The Admin overview returned live metrics for users, bans, reservations, groups and recent activity.
- Swagger API documentation loaded at `/api/docs`.
- The implementation mark remains 32.25/40; the manual check confirms the corrected repository and deployment rather than the original invalid form URL.
- A disposable group test confirmed that a nonmember was denied access, an added member could read the group, and that member could not rename the group or grant themselves create permission. The test group was deleted and its deletion verified.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Access token still accepted after logout (admin2, user1).

### Form Correction After Your Email (2 Dec 2026)

You emailed that the GitHub repository field in the original form held a Vercel link by mistake and sent all the correct links. The faculty record and the student form now hold the corrected repository, frontend, API docs, FINAL_REPORT.md, report PDF and video links.

- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| API record tests | Could not run (no reachable OpenAPI schema) | No usable API schema or login. |
| Read-only API sweep (GET routes) | 20 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 24 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2220229/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2220229/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2220229/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- After sign-out, clear the stored token and redirect protected pages to the login page.
- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 25 Available, 2 Partial, 0 Not available (27 items).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/security.py:5`, `backend/app/security.py:6`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/security.py:5`, `backend/app/security.py:6`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/config.py:7`, `backend/app/config.py:18`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/deps.py:3`, `backend/app/deps.py:42`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/app/config.py:17`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, role, sub. (`backend/app/deps.py:3`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/security.py:81`, `backend/app/access.py:23`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | Live: sitneat_refresh: HttpOnly, not Secure. (`backend/app/routers/auth.py:84`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/app/models.py:144`, `backend/app/models.py:145`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/routers/auth.py:210`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/database.py:71`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (13 places). (`backend/app/access.py:14`, `backend/app/access.py:19`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (assign, create, edit) are defined and enforced in 15 place(s). The frontend shows the member permissions. (`backend/app/routers/groups.py:74`, `backend/app/routers/groups.py:75`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/access.py:41`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:2`, `frontend/src/App.tsx:19`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/routers/admin.py:118`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/routers/admin.py:136`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/routers/admin.py:33`) |
| Role change | Available | Admin role change found. (`backend/app/routers/admin.py:211`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/routers/admin.py:82`, `backend/app/routers/admin.py:84`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/models.py:44`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:84`) |
| No secrets in the repository (only .env.example) | Partial | A default secret is hard-coded as a fallback (backend/app/config.py:6). The app should refuse to start without a real secret from the environment. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`.env.example:14`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 19 Pass, 1 Needs attention, 2 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | sitneat_refresh: HttpOnly, not Secure | Needs attention |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 21 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (9, sentinel id, empty body) | 403 for every route | HTTP 403 x9 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to /unauthorized | Pass |
| Browser | Protected page after signing out | login page | still shown for admin2, user1, user2, user3 | Needs attention |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/v1/admin/overview` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: email |
| Groups moderation | `/api/v1/admin/groups` | HTTP 200 | HTTP 403 | application/json |

**Ordinary user opening the admin page in the browser:** redirected to /unauthorized.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2220229/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/overview` without a token: HTTP 401 (denied).](screenshots/2220229/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/overview` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2220229/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /unauthorized (account details masked).](screenshots/2220229/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to /unauthorized (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | HTTP 400 | Not tested | Not tested | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Not tested | Not tested | Not tested |
| Member B | create only (no edit, no delete) | HTTP 400 | Not tested | Not tested | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Not tested | Not tested | Not tested |
| Not a member | none | Denied (HTTP 403) | Not tested | Not tested | Not tested |

**Result:** inconclusive. The group item route did not accept the test data, so the actions could not be compared.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 4 of 5 submitted accounts signed in (could not sign in: admin1).
- **Pages that mention groups, teams, members, roles or permissions:** `/admin`, `/book`, `/groups`, `/manage`, `/profile`, `/reservations`.
- **Different screens for different accounts:** `/groups` (different buttons); `/reservations` (different buttons).
- **API:** 53 routes were called with each signed-in account (published schema). **32** gave different access to different accounts, **6** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `POST /api/v1/reservations` | admin1, admin2, user1 | user2, user3 |
| `GET /api/v1/reservations/mine` | admin1, admin2, user1 | user2, user3 |
| `GET /api/v1/reservations/today` | user2, user3 | admin1, admin2, user1 |
| `PATCH /api/v1/reservations/{reservation_id}` | admin1, admin2, user1 | user2, user3 |
| `DELETE /api/v1/reservations/{reservation_id}` | user1 | admin1, admin2, user2, user3 |
| `PATCH /api/v1/reservations/{reservation_id}/status` | user2, user3 | admin1, admin2, user1 |

- **Group permissions:** members with different permissions received the same access (new labelled test users).
- **Code review:** roles in code: customer, staff, manager, user, admin, ck_user_role; role-based checks found in 8 place(s).

![user1 view of /today](screenshots/2220229/hand_ui_user1_1.png)

![user1 view of /groups](screenshots/2220229/hand_ui_user1_2.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2220229/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Partly done or weak**

- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (79 tracked files, 22 backend source files, 20 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 13 backend files, and the frontend is React with 20 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`.
- Frontend has: `components/`, `pages/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | `backend/app/routers/admin.py` has 574 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Frontend | `frontend/src/pages/ManagerPage.tsx` has 704 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |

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
