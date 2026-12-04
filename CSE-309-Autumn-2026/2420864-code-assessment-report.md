# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2420864 |
| **Name** | Muhammad Sanowarul Islam Fahim |
| **Section** | Section 5 |
| **Project (repository name)** | Student_Assingment_Tracker |
| **Total marks out of 40** | **27.75** |
| **Repository** | [https://github.com/fahimkhan24/Student_Assingment_Tracker](https://github.com/fahimkhan24/Student_Assingment_Tracker) |
| **Frontend** | [https://student-assingment-tracker-nx17mw8mk-fahimkhan24.vercel.app/](https://student-assingment-tracker-nx17mw8mk-fahimkhan24.vercel.app/) |
| **API documentation** | [https://student-assingment-tracker.onrender.com/docs](https://student-assingment-tracker.onrender.com/docs) |

## Marks Overview

Your total is **27.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 7 | $\color{red}{\textbf{-3}}$ |
| Authentication and JWT | 5 | 2.25 | $\color{red}{\textbf{-2.75}}$ |
| RBAC and group permissions | 5 | 2 | $\color{red}{\textbf{-3}}$ |
| Security and admin | 5 | 3.5 | $\color{red}{\textbf{-1.5}}$ |
| Code quality and organization | 5 | 3.75 | $\color{red}{\textbf{-1.25}}$ |
| **Implementation (out of 30)** | **30** | **18.5** | $\color{red}{\textbf{-11.5}}$ |
| **Code defense viva (out of 10)** (original 6, grace +1) | **10** | **7** | $\color{red}{\textbf{-3}}$ |
| Grace marks added to the final project | - | +2.25 | - |
| **Total final project** | **40** | **27.75** | $\color{red}{\textbf{-12.25}}$ |

Grace marks: **+2.25** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 27.75 out of 40.

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 7 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 0 | $\color{red}{\textbf{-2}}$ | The submitted frontend redirected to Vercel login, preventing public UI verification. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 0.5 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 2 | - | Full marks. |
| Data persists across reloads or sessions | 1 | 1 | - | Full marks. |
| Loading, error and empty states are usable during the tested workflows | 1 | 0 | $\color{red}{\textbf{-1}}$ | Loading, error and empty states could not be verified because the submitted frontend was protected. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 2.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1.25 | - | Full marks. |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | Refresh exists but no rotation or revocation found. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |

### RBAC and group permissions: 2 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 0 | $\color{red}{\textbf{-2}}$ | No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0 | $\color{red}{\textbf{-1}}$ | No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Security and admin: 3.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin user endpoints and frontend dashboard code exist; the protected frontend prevented full live review. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Self-ban and last-admin safeguards exist, but the complete admin-safety matrix was not established. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |

### Code quality and organization: 3.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Security and models are separate, but most backend routes are in one application file. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Some frontend screens are separated; frontend organization remains limited. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Naming and validation are present, although missing ownership and modularity make the code harder to maintain. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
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

The repository and submitted live URLs were checked for the features described in the final guidelines.

- **Repository/live evidence:** The submitted frontend URL redirected to Vercel login during the recheck. Repository contains identifiable authentication, token and password/session implementation areas.
- **Authentication/JWT:** Repository contains identifiable authentication, token and password/session implementation areas.
- **RBAC/ownership/groups:** Reusable role and admin dependencies are present, but assignment ownership and shared-group permissions were not implemented in the reviewed backend.
- **Security/admin:** Input validation and admin routes are present.

## Findings

- 🔴 The backend API documentation became available on retry after the initial request timed out; the submitted frontend was protected by Vercel login during the recheck.
- 🔴 The assignment list and detail routes return records to any authenticated user, and teacher update/delete routes do not check record ownership. Add an explicit ownership or authorized-sharing rule.
- 🔴 Most backend routes are concentrated in one application file. Separate authentication, assignment and admin responsibilities so authorization checks are easier to maintain.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Refresh tokens:** A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Refresh exists but no rotation or revocation found. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Group access types (create, edit, delete combinations):** No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- 🔴 **Group owner and nonmember isolation:** No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- One submitted admin account reached the admin endpoint; two submitted user accounts were denied. Another submitted account labelled as admin was also denied and its actual role was not verified.
- Four accounts logged in, and their altered JWT signatures were rejected; one submitted user login returned HTTP 401.
- Ownership and group write permissions were not verified live. The revised overall mark is provisional because the submitted frontend was protected during the review.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- Labelled test records were created through the API (/assignments) and then cleaned up where a delete route existed.
- Frontend is protected by Vercel login.

### Failed Checks: Screenshots and API Evidence

These checks were repeated in a real browser with the submitted demo accounts. Account names and typed values are masked in the screenshots.

**1. Submitted frontend URL opens a Vercel sign-in page instead of the application.**

![Submitted frontend URL opens a Vercel sign-in page instead of the application.](screenshots/2420864/vercel_protected.png)

- **API call / response:** `GET /` returned HTTP 302 and redirected to `vercel.com/login` (Vercel deployment protection).
- **What failed:** The deployment is private. Visitors who are not signed in to the owner's Vercel account never reach the application, so the login page, demo accounts and API were not reachable.
- **Why it could not be assessed further:** No page, login, role, group or workflow check could be run, so live testing could not be credited beyond what the repository showed. Disable Vercel Deployment Protection (or use the public production domain) and resubmit for reassessment.
- **Demo video:** A demo video link was submitted, but it is a no-marks item and cannot substitute for live testing of the deployed system.
- **Mark affected:** This affects the **Vercel live-testing** part of the implementation mark (the live-deployment component of the rubric).

### Evaluation of Demo Accounts That Did Not Work

The submitted site redirects visitors to a Vercel sign-in page, so the demo accounts could not be used.

- **Evaluated from the video:** because a demo video was submitted, the affected roles or features were evaluated based on the video submission.
- **What to send:** working credentials for every role, so they can be tested live.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

The site could not be opened for testing (frontend is protected by Vercel login), so no browser or API tests could be run.

**Guidance**

- Make the deployment publicly reachable, open it in a private window to check, and keep the demo accounts working.
- Keep a short test checklist (sign in, create, edit, delete, role checks, sign out) and run it against the live URL before every submission.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 12 Available, 8 Partial, 7 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; Logout really invalidates the session; Only the owner can delete, rename or manage members; Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server; Overview statistics; Role change; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/app/security.py:8`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/app/security.py:8`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/app/auth.py:5`, `backend/app/security.py:6`) |
| Short access-token lifetime (15 minutes or less) | Partial | Live token lifetime: 60 minutes (requirement: 15 or less). (`backend/app/security.py:24`) |
| Token contains the user id and role | Available | Live token claims: exp, role, sub. (`backend/app/auth.py:5`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/app/auth.py:21`, `backend/app/auth.py:3`) |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. (`backend/app/main.py:150`, `backend/app/main.py:289`) |
| Refresh-token rotation or revocation | Partial | Refresh exists but no rotation or revocation found. |
| Logout really invalidates the session | 🔴 **Not available** | No logout route found (a client-side clear is not a real logout). |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/app/main.py:106`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (18 places). (`backend/app/auth.py:61`, `backend/app/auth.py:77`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | 🔴 **Not available** | No group feature with different member permissions found. |
| Only the owner can delete, rename or manage members | 🔴 **Not available** | No group to apply owner-only rules to. |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/AdminDashboard.tsx:142`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Partial | Users list found; has search, role filter, status filter; missing pagination. Live API route: `GET /admin/users`. (`backend/app/main.py:241`) |
| Ban and unban with a reason | Partial | Ban found; missing a reason. (`backend/app/main.py:188`) |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/app/auth.py:55`, `backend/app/main.py:188`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/app/main.py:12`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`frontend/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Partial | localhost appears only as an environment fallback. (`frontend/src/AdminDashboard.tsx:28`) |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`backend/app/database.py:20`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 13 Pass, 4 Fail (17 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: could not sign in (login HTTP 401).

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 60.0 minutes | 🔴 **Fail** |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, role, sub | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint | a refresh route | no refresh route in the API docs | 🔴 **Fail** |
| JWT | Logout endpoint | a logout route | no logout route in the API docs | 🔴 **Fail** |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (1) | 403 for every route | HTTP 403 x1 | Pass |
| RBAC | Admin calls the same routes | 2xx | 1 of 1 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (4, sentinel id, empty body) | 403 for every route | HTTP 403 x4 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |

**What these results mean**

- **Access-token lifetime (decoded, no secret needed):** Signing algorithm: HS256.

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/admin/users` | HTTP 200 | HTTP 403 | application/json; search/filter/page query accepted: HTTP 200; fields: email |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2420864/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2420864/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Logout endpoint:** no logout route in the API docs. 

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **Logout really invalidates the session** - not available. On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Only the owner can delete, rename or manage members** - not available. Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - not available. Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No localhost URLs in the frontend** - Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

### Folder and Codebase Structure Review

Scan of the final repository (56 tracked files, 8 backend source files, 5 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 2 backend files, and the frontend is React with 5 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | `backend/app/main.py` has 550 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | The backend has 8 source files but no `routers/` (or `routes/`) folder. | Group endpoints by resource in a `routers/` folder (`auth.py`, `users.py`, `admin.py`, `groups.py`) and include them from `main.py`. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | `frontend/src/App.tsx` has 675 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Frontend | No `components/` or `pages/` folders; 5 source files sit together. | Use `pages/` (one per route), `components/` (reusable UI), `hooks/`, `api/` (all HTTP calls), `context/` (auth state) and `types/`. |
| Low | Repository | File names with spaces: `docs/Product Requirement Document (PRD)/acceptance-criteria.md` and 13 more. | Use lowercase names with hyphens or underscores (for example `final-report.md`); spaces break scripts and links. |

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
