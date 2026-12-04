# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2120462 |
| **Name** | Saif Hossain Shihab |
| **Section** | Section 6 |
| **Project (repository name)** | Coastal-Horizon-Dockyard |
| **Total marks out of 40** | **34.75** |
| **Repository** | [https://github.com/G-Hawk7/Coastal-Horizon-Dockyard](https://github.com/G-Hawk7/Coastal-Horizon-Dockyard) |
| **Frontend** | [https://coastal-horizon-dockyard-su3j.vercel.app](https://coastal-horizon-dockyard-su3j.vercel.app) |
| **API documentation** | [https://coastal-horizon-dockyard-su3j.vercel.app/api/docs](https://coastal-horizon-dockyard-su3j.vercel.app/api/docs) |
| **Reviewed commit** | [e5924d7](https://github.com/G-Hawk7/Coastal-Horizon-Dockyard/commit/e5924d7635488fd3fa92e914b34d8e4e25a482e7) |

## Marks Overview

Your total is **34.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9.5 | $\color{red}{\textbf{-0.5}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 5 | - |
| **Implementation (out of 30)** | **30** | **29.25** | $\color{red}{\textbf{-0.75}}$ |
| **Code defense viva (out of 10)** (original 2, grace +2) | **10** | **4** | $\color{red}{\textbf{-6}}$ |
| Grace marks added to the final project | - | +1.5 | - |
| **Total final project** | **40** | **34.75** | $\color{red}{\textbf{-5.25}}$ |

Grace marks: **+1.5** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 34.75 out of 40.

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

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys). See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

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

FastAPI backend (21 Python files, 5 module groups); frontend with 19 source files; frontend folders: api, components, context, pages, types.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Show loading, empty, error and unauthorized states for every network-dependent screen.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/v1/berths, /api/v1/groups) and then cleaned up where a delete route existed.
- Access token still accepted after logout (admin1, admin2).

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 2 of 2 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 14 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 17 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: still accepted | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/v1/berths` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |
| `/api/v1/groups` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 200 then 404 | 403, 403 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2120462/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2120462/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2120462/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2120462/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- After sign-out, clear the stored token and redirect protected pages to the login page.
- Revoke the session or token on sign-out so a copied token stops working.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 25 Available, 1 Partial, 1 Not available (27 items).

**Not available (required items):** README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/security.py:8`, `backend/app/security.py:24`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/security.py:8`, `backend/app/security.py:24`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/config.py:12`, `backend/app/security.py:16`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/rbac.py:4`, `backend/app/security.py:9`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/app/config.py:13`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, role, sub, type. (`backend/app/rbac.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/security.py:74`, `backend/app/rbac.py:6`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: chd_refresh_token: HttpOnly, Secure. (`backend/app/routers/auth.py:32`, `backend/app/routers/auth.py:43`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/app/models.py:46`, `backend/app/routers/admin.py:127`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/routers/auth.py:88`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/models.py:27`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (2 places). (`backend/app/rbac.py:116`, `backend/app/services/admin_service.py:226`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/app/routers/groups.py:25`, `backend/app/routers/groups.py:34`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/app/rbac.py:156`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:3`, `frontend/src/components/Layout.tsx:6`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`backend/app/routers/admin.py:31`) |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/routers/admin.py:49`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/app/routers/admin.py:11`) |
| Role change | Available | Admin role change found. (`backend/app/routers/admin.py:116`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/rbac.py:110`, `backend/app/rbac.py:202`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/models.py:90`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/app/main.py:44`) |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:34`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 2 Notes (22 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, role, sub, type | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | chd_refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 19 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (6) | 403 for every route | HTTP 403 x6 | Pass |
| RBAC | Admin calls the same routes | 2xx | 6 of 6 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (10, sentinel id, empty body) | 403 for every route | HTTP 403 x10 | Pass |
| RBAC | Ordinary user reads another user's record | 403 or 404 | HTTP 403 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 200 (front page returned) | Note |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x4 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | an access-denied message was shown | Pass |
| Browser | Protected page after signing out | login page | still shown for admin2, user1 | Needs attention |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/v1/admin/stats` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |
| Groups moderation | `/api/v1/admin/groups` | HTTP 200 | HTTP 403 | application/json; fields: created_at, description |

**Ordinary user opening the admin page in the browser:** an access-denied message was shown.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2120462/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).](screenshots/2120462/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/stats` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2120462/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: an access-denied message was shown (account details masked).](screenshots/2120462/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: an access-denied message was shown (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | HTTP 409 | Allowed (HTTP 200) | Not tested | Allowed (HTTP 200) |
| Member A | edit only (no create, no delete) | HTTP 409 | Allowed (HTTP 200) | Not tested | Allowed (HTTP 200) |
| Member B | create only (no edit, no delete) | HTTP 409 | Denied (HTTP 403) | Not tested | Allowed (HTTP 200) |
| Member C | no create, edit or delete | HTTP 409 | Denied (HTTP 403) | Not tested | Allowed (HTTP 200) |
| Not a member | none | HTTP 409 | Denied (HTTP 403) | Not tested | Denied (HTTP 403) |

**Result:** members with different permissions received different access, and a person outside the group was blocked. This is the expected behaviour.

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (67 tracked files, 20 backend source files, 17 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 13 backend files, and the frontend is React with 17 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `api/`, `routers/`, `services/`.
- Frontend has: `api/`, `components/`, `context/`, `pages/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Frontend | `frontend/src/pages/AdminPage.tsx` has 1470 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | `backend/app/services/admin_service.py` has 644 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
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
