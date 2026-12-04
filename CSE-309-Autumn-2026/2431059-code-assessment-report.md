# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2431059 |
| **Name** | Yeahia Ibne Rafiq |
| **Section** | Section 5 |
| **Project (repository name)** | Prospekt |
| **Total marks out of 40** | **37.5** |
| **Repository** | [https://github.com/LDucky-2/Prospekt](https://github.com/LDucky-2/Prospekt) |
| **Frontend** | [https://prospekt-beta.vercel.app/](https://prospekt-beta.vercel.app/) |
| **API documentation** | [https://prospekt-beta.vercel.app/api/docs](https://prospekt-beta.vercel.app/api/docs) |
| **Reviewed commit** | [4dd4b8e](https://github.com/LDucky-2/Prospekt/commit/4dd4b8e0eddf9a79af2ae140b34123936ade4fc6) |

## Marks Overview

Your total is **37.5 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9 | $\color{red}{\textbf{-1}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 4 | $\color{red}{\textbf{-1}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **27.5** | $\color{red}{\textbf{-2.5}}$ |
| **Code defense viva (out of 10)** (original 10, already at the maximum) | **10** | **10** | - |
| **Total final project** | **40** | **37.5** | $\color{red}{\textbf{-2.5}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 1.25 | - | Full marks. |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 4 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0 | $\color{red}{\textbf{-1}}$ | No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |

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
| Frontend components, pages and API handling are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend sources use 1 organizational folders (services). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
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

FastAPI backend (27 Python files, 5 module groups); frontend with 4 source files; frontend folders: services.

Strong areas in the reviewed evidence: api documentation and live api contract, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 3 of 5 submitted accounts logged in; ordinary users were denied the selected admin endpoint. Make every submitted demo account log in on the deployed system.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Frontend organization:** Frontend sources use 1 organizational folders (services). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Group owner and nonmember isolation:** No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 3 logged in; 1 admin account(s) reached the admin check and 2 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/api/v1/universities) and then cleaned up where a delete route existed.

### Retest After Your Email (2 Dec 2026)

You emailed that the admin2 account had been deactivated and the editor3 account had not been created, and sent working details for both. The faculty record and the student form hold them.

- **Retest result:** 5 of 5 demo accounts signed in through the browser (5 pages opened).
- **Ordinary user opening an admin page:** page rendered.
- **API record test:** 1 of 1 routes accepted a new test record.
- **Marks:** the live-testing, JWT, RBAC and admin parts were reassessed with these accounts; see the end-to-end sections below.

- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 1 of 1 routes accepted a new record | Creating with valid data should return 201. |
| Read-only API sweep (GET routes) | 6 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 5 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | rendered | Ordinary users must not see admin data. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/api/v1/universities` | HTTP 201 | HTTP 200 | HTTP 404 | HTTP 404 then 404 | 200, 204 |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2431059/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2431059/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2431059/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- Hide or block admin pages for ordinary users in the frontend too, and keep the server-side role check.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 23 Available, 1 Partial, 3 Not available (27 items).

**Not available (required items):** Only the owner can delete, rename or manage members; Overview statistics; Ban and unban with a reason.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/auth/security.py:9`, `backend/app/auth/security.py:22`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/auth/security.py:9`, `backend/app/auth/security.py:22`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/app/auth/security.py:22`, `backend/app/auth/security.py:23`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/auth/dependencies.py:5`, `backend/app/auth/dependencies.py:36`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/app/auth/router.py:74`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, role, sub. (`backend/app/auth/dependencies.py:5`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/auth/dependencies.py:34`, `backend/app/auth/dependencies.py:23`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: prospekt_refresh: HttpOnly, Secure. (`backend/app/auth/router.py:42`, `backend/app/auth/router.py:50`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/app/admin/router.py:155`, `backend/app/admin/router.py:185`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/app/activity/models.py:18`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/admin/router.py:42`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (3 places). (`backend/app/admin/router.py:121`, `backend/app/rbac/dependencies.py:18`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | A role-to-permission matrix is defined and enforced through permission checks in 15 place(s) (roles hold different action combinations). The frontend shows the member permissions. (`backend/app/admin/router.py:24`, `backend/app/admin/router.py:38`) |
| Only the owner can delete, rename or manage members | 🔴 **Not available** | No group to apply owner-only rules to. |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:574`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/app/admin/router.py:36`) |
| Ban and unban with a reason | 🔴 **Not available** | No admin ban/unban found. |
| Role change | Available | Admin role change found. (`backend/app/admin/router.py:101`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/activity/repository.py:15`, `backend/app/admin/router.py:29`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/activity/models.py:39`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`backend/main.py:94`) |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`backend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/app/config.py:13`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Notes (21 checks).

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
| JWT | Refresh cookie flags | HttpOnly (and Secure) | prospekt_refresh: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 3 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 204 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (2) | 403 for every route | HTTP 403 x2 | Pass |
| RBAC | Admin calls the same routes | 2xx | 2 of 2 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (4, sentinel id, empty body) | 403 for every route | HTTP 403 x4 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Direct link to the admin page (deep link / reload) | the app loads and applies the role rule | the site returned a 404 page for the direct URL (deep link not working) | 🔴 **Fail** |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/api/v1/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 500; fields: created_at, email |

**Ordinary user opening the admin page in the browser:** the site returned a 404 page for the direct URL (deep link not working).

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2431059/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).](screenshots/2431059/rbac_denied_api.png)

*Browser request to the protected API route `/api/v1/admin/users` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2431059/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).](screenshots/2431059/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: the site returned a 404 page for the direct URL (deep link not working) (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 5 of 5 submitted accounts signed in.
- **Pages that mention groups, teams, members, roles or permissions:** none were found in the navigation.
- **Different screens for different accounts:** `/` (different buttons).
- **API:** 17 routes were called with each signed-in account (published schema). **7** gave different access to different accounts, **0** of them between ordinary users.

| Route | Denied for | Allowed for |
|---|---|---|
| `GET /api/v1/admin/users` | admin2, user1, user2, user3 | admin1 |
| `POST /api/v1/admin/users` | admin2, user1, user2, user3 | admin1 |
| `PATCH /api/v1/admin/users/{user_id}/role` | admin2, user1, user2, user3 | admin1 |
| `PATCH /api/v1/admin/users/{user_id}/status` | admin2, user1, user2, user3 | admin1 |
| `DELETE /api/v1/admin/users/{user_id}` | admin2, user1, user2, user3 | admin1 |
| `GET /api/v1/admin/logs` | admin2, user1, user2, user3 | admin1 |

- **Group permissions:** not testable live (no group or team feature with member routes was found in the API schema).
- **Code review:** roles in code: editor, admin; role-based checks found in 13 place(s).

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Deep links return a 404 page:** opening the admin URL directly (or reloading a page) did not load the app. Add a rewrite in `vercel.json` (`{"rewrites": [{"source": "/(.*)", "destination": "/index.html"}]}`) so every route is served by the single-page app.

**Required items that are not available**

- 🔴 **Only the owner can delete, rename or manage members** - not available. Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Ban and unban with a reason** - not available. Add ban and unban endpoints that store the reason, the admin and the time.

**Partly done or weak**

- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.

### Folder and Codebase Structure Review

Scan of the final repository (72 tracked files, 27 backend source files, 3 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 12 backend files, and the frontend is React with 3 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is organised in 3 feature modules with their own router/service files.
- Frontend has: `services/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Frontend | `frontend/src/App.tsx` has 1159 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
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
