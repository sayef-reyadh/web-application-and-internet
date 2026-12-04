# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2210949 |
| **Name** | Nusrat Jahan Nupur |
| **Section** | Section 6 |
| **Project (repository name)** | sugar-bloom-bakery |
| **Total marks out of 40** | **30.25** |
| **Repository** | [https://github.com/nusrat10-cell/sugar-bloom-bakery](https://github.com/nusrat10-cell/sugar-bloom-bakery) |
| **Frontend** | [https://sugar-bloom-bakery-h3gowu8z5-nusrat10-cell.vercel.app/](https://sugar-bloom-bakery-h3gowu8z5-nusrat10-cell.vercel.app/) |
| **API documentation** | [https://sugar-bloom-bakery-1.onrender.com/](https://sugar-bloom-bakery-1.onrender.com/) |
| **Reviewed commit** | [5e2eef0](https://github.com/nusrat10-cell/sugar-bloom-bakery/commit/5e2eef01e735eaffeaa176d5ad1a1bf3e0e1291f) |

## Marks Overview

Your total is **30.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 6 | $\color{red}{\textbf{-4}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 2.75 | $\color{red}{\textbf{-2.25}}$ |
| **Implementation (out of 30)** | **30** | **23.5** | $\color{red}{\textbf{-6.5}}$ |
| **Code defense viva (out of 10)** (original 4, grace +1.5) | **10** | **5.5** | $\color{red}{\textbf{-4.5}}$ |
| Grace marks added to the final project | - | +1.25 | - |
| **Total final project** | **40** | **30.25** | $\color{red}{\textbf{-9.75}}$ |

Grace marks: **+1.25** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 30.25 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 6 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 0 | $\color{red}{\textbf{-2}}$ | The submitted frontend could not be verified (protected by Vercel login). Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 0.5 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0 | $\color{red}{\textbf{-1}}$ | Frontend state handling could not be verified. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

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
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | No secrets found, but there is no .env.example listing the required variables.. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Code quality and organization: 2.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Backend responsibilities use 1 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Frontend sources use 0 organizational folders (none). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | The assessed code has a very large backend module (1275 lines). Keep modules small enough to review. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Project setup and run instructions are clear and reproducible | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | README run instructions not found. Document how to install and run the project, including environment variables. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

### Code defense viva: 5.5 out of 10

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

FastAPI backend (7 Python files, 1 module groups); frontend with 5 source files.

Strong areas in the reviewed evidence: api documentation and live api contract, password storage and login, access-token lifetime and validation, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend could not be verified (protected by Vercel login). Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 4 of 5 submitted accounts logged in; ordinary users were denied the selected admin endpoint. Make every submitted demo account log in on the deployed system. No marks were deducted for this submission mistake; grace marks were given.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend state handling could not be verified. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Backend module structure:** Backend responsibilities use 1 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Frontend organization:** Frontend sources use 0 organizational folders (none). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Maintainability:** The assessed code has a very large backend module (1275 lines). Keep modules small enough to review.
- 🔴 **Run documentation:** README run instructions not found. Document how to install and run the project, including environment variables.

## Future Scope

- Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- Document how to install and run the project, including environment variables.
- Show loading, empty, error and unauthorized states for every network-dependent screen.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 4 logged in; 1 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: protected by Vercel login.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- Labelled test records were created through the API (/api/groups, /api/products) and then cleaned up where a delete route existed.
- Frontend is protected by Vercel login.

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. Submitted frontend URL opens a Vercel sign-in page instead of the application.**

![Submitted frontend URL opens a Vercel sign-in page instead of the application.](screenshots/2210949/vercel_protected.png)

- **API call / response:** `GET /` returned HTTP 302 and redirected to `vercel.com/login` (Vercel deployment protection).
- **What failed:** The deployment is private. Visitors who are not signed in to the owner's Vercel account never reach the application, so the login page, demo accounts and API were not reachable.
- **Why it could not be assessed further:** No page, login, role, group or workflow check could be run, so live testing could not be credited beyond what the repository showed. Disable Vercel Deployment Protection (or use the public production domain) and resubmit for reassessment.
- **Demo video:** No demo video was submitted, so there was no alternative recording from which to assess the functionality that could not be tested live.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Evaluation of Demo Accounts That Did Not Work

The submitted site redirects visitors to a Vercel sign-in page, so the demo logins could not be used.

- **Unable to verify:** no demo video was provided either, so the affected roles or features could not be checked in any other way.
- **What to send:** working credentials for every role, or a demo video link.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

The site could not be opened for testing (frontend is protected by Vercel login), so no browser or API tests could be run.

**Guidance**

- Make the deployment publicly reachable, open it in a private window to check, and keep the demo accounts working.
- Keep a short test checklist (sign in, create, edit, delete, role checks, sign out) and run it against the live URL before every submission.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 18 Available, 9 Partial, 0 Not available (27 items).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/security.py:4`, `backend/security.py:13`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/security.py:4`, `backend/security.py:13`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/config.py:10`, `backend/security.py:11`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/rbac.py:4`, `backend/security.py:5`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/config.py:11`) |
| Token contains the user id and role | Available | Live token claims: exp, iat, role, sub, username. (`backend/rbac.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/security.py:48`, `backend/rbac.py:3`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`backend/main.py:51`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/main.py:84`, `backend/main.py:308`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/main.py:366`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/main.py:93`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (3 places). (`backend/main.py:1022`, `backend/rbac.py:66`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/main.py:165`, `backend/main.py:864`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/main.py:585`) |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:265`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/overview`. Details were not confirmed. |
| Users list with search, filters and pagination | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/users`. Details were not confirmed. |
| Ban and unban with a reason | Partial | Not clearly found in the code scan, but the live API has `PATCH /api/admin/users/{user_id}/ban`. Details were not confirmed. |
| Role change | Partial | Not clearly found in the code scan, but the live API has `PATCH /api/admin/users/{user_id}/role`. Details were not confirmed. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/main.py:1058`, `backend/main.py:1105`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/main.py:8`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Partial | localhost appears only as an environment fallback. (`frontend/src/App.tsx:193`) |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:3`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Partial | UI covers: loading, error, responsive. Missing: empty. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 20 Pass, 1 Notes (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, iat, role, sub, username | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 14 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 200 | Note |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (5) | 403 for every route | HTTP 403 x5 | Pass |
| RBAC | Admin calls the same routes | 2xx | 5 of 5 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (4, sentinel id, empty body) | 403 for every route | HTTP 403 x4 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (2 routes) | 403 or 404 | HTTP 403 x4 | Pass |

**What these results mean**

- **Old access token right after logout:** Access tokens are stateless; they stay valid until they expire unless the server tracks them (a short lifetime limits the risk).

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/overview` | HTTP 200 | HTTP 403 | application/json |
| Users list | `/api/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: created_at, email |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2210949/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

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

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Partly done or weak**

- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Overview statistics** - Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.
- 🔴 **No localhost URLs in the frontend** - Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.
- 🔴 **Responsive layout with loading, error and empty states** - Add loading, error and empty states to every page, and responsive layout rules for phone widths.

### Folder and Codebase Structure Review

Scan of the final repository (37 tracked files, 6 backend source files, 4 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 3 backend files, and the frontend is React with 4 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/main.py` has 1275 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 Medium | Backend | The backend has 6 source files but no `routers/` (or `routes/`) folder. | Group endpoints by resource in a `routers/` folder (`auth.py`, `users.py`, `admin.py`, `groups.py`) and include them from `main.py`. |
| 🔴 Medium | Frontend | `frontend/src/App.tsx` has 834 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Frontend | No `components/` or `pages/` folders; 4 source files sit together. | Use `pages/` (one per route), `components/` (reusable UI), `hooks/`, `api/` (all HTTP calls), `context/` (auth state) and `types/`. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
| Low | Documentation | The README does not describe: setup/run steps, environment variables, live URLs. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |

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
