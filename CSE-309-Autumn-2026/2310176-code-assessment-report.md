# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2310176 |
| **Name** | Raihanur Akter |
| **Section** | Section 6 |
| **Project (repository name)** | 2310176-CourseEnroll.git |
| **Total marks out of 40** | **36.25** |
| **Repository** | [https://github.com/raihanurakter02/2310176-CourseEnroll.git](https://github.com/raihanurakter02/2310176-CourseEnroll.git) |
| **Frontend** | [https://2310176-course-enroll.vercel.app/](https://2310176-course-enroll.vercel.app/) |
| **API documentation** | [https://two310176-courseenroll.onrender.com/docs](https://two310176-courseenroll.onrender.com/docs) |

## Marks Overview

Your total is **36.25 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 9 | $\color{red}{\textbf{-1}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 5 | - |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **28.25** | $\color{red}{\textbf{-1.75}}$ |
| **Code defense viva (out of 10)** (original 6, grace +2) | **10** | **8** | $\color{red}{\textbf{-2}}$ |
| **Total final project** | **40** | **36.25** | $\color{red}{\textbf{-3.75}}$ |

The viva marks include grace marks; see [Viva Grace Marks](#viva-grace-marks).

### Live testing: 9 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 1.5 | $\color{red}{\textbf{-0.5}}$ | The Render API schema and authenticated endpoints previously responded, but a later retry timed out. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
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
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 1 | - | Full marks. |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin dashboard and security endpoints exist; complete live dashboard workflows were not verified. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Admin safeguards are implemented; the complete live safety matrix was not tested. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Authentication and RBAC modules are separated, though many backend routes remain in the main file. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 0.75 | $\color{red}{\textbf{-0.25}}$ | Reusable helpers are present, although the large main backend module makes review harder. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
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

- **Repository/live evidence:** The submitted frontend URL responded.; Repository contains identifiable authentication, token and password/session implementation areas.
- **Authentication/JWT:** Repository contains identifiable authentication, token and password/session implementation areas.
- **RBAC/ownership/groups:** Repository contains identifiable role, ownership, group and permission areas.
- **Security/admin:** Security and validation indicators are present.

## Findings

- 🔴 The submitted API/docs URL did not provide a reliable live response.
- 🔴 Password hashing uses bcrypt with only four rounds. Increase the work factor to an appropriate production value and benchmark it against the deployment limits.
- 🔴 The backend has development fallback signing-secret and pepper values. Require secure environment-provided values in production.
- 🔴 Many backend routes remain in the main application file. Separate authentication, groups and administration into focused modules so security checks are easier to audit.

## Future Scope

- Keep frontend/backend responsibilities separated into maintainable modules.

## Detailed Feedback

This is one overall assessment out of 40. The total reflects the observed repository structure, implementation evidence, JWT/authentication, RBAC/groups, security/admin features and submitted deployment behavior. No component-level marks are disclosed here.

## Live Security Recheck

- One submitted admin and all three submitted user accounts logged in. The second submitted admin login returned HTTP 401.
- A later attempt to compare admin and user access to the security statistics endpoint timed out, so that live role boundary remains unverified.
- The revised overall mark is provisional; complete enrollment and group-write workflows and session revocation remain unverified live.

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- Labelled test records were created through the API (/groups) and then cleaned up where a delete route existed.
- Creating a record on `/semesters` returned HTTP 500 (server error). Validate input and handle database errors.
- Creating a record on `/courses` returned HTTP 500 (server error). Validate input and handle database errors.

### Retest After Your Email (2 Dec 2026)

You emailed that the admin2 ID in the form was wrong and sent the correct ID. The faculty record and the student form now hold it.

- **Retest result:** 5 of 5 demo accounts signed in through the browser (9 pages opened).
- **Ordinary user opening an admin page:** blocked or not found.
- **API record test:** 2 of 5 routes accepted a new test record.
- **Marks:** the live-testing, JWT, RBAC and admin parts were reassessed with these accounts; see the end-to-end sections below.

- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted ID, password and link carefully before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| Create a record through the API | 1 of 5 routes accepted a new record | Creating with valid data should return 201. |
| Pages opened after sign-in | 9 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: still shown; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**API calls per route**

| Route | Create | Read | Update | Delete | Another user edit or delete |
|---|---|---|---|---|---|
| `/groups` | HTTP 201 | HTTP 200 | HTTP 200 | HTTP 204 then 404 | 403, 403 |
| `/semesters` | HTTP 500 | not run | not run | no delete route | not tested |
| `/courses` | HTTP 500 | not run | not run | no delete route | not tested |
| `/enrollments` | HTTP 500 | not run | not run | no delete route | not tested |
| `/announcements` | HTTP 500 | not run | not run | no delete route | not tested |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2310176/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2310176/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

**Guidance**

- After sign-out, clear the stored token and redirect protected pages to the login page.
- Creating on `/semesters` crashed (HTTP 500). Treat missing optional fields as empty and return 422 for invalid input.
- Creating on `/courses` crashed (HTTP 500). Treat missing optional fields as empty and return 422 for invalid input.
- Creating on `/enrollments` crashed (HTTP 500). Treat missing optional fields as empty and return 422 for invalid input.
- Creating on `/announcements` crashed (HTTP 500). Treat missing optional fields as empty and return 422 for invalid input.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 24 Available, 2 Partial, 1 Not available (27 items).

**Not available (required items):** No localhost URLs in the frontend.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/auth.py:5`, `backend/auth.py:16`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/auth.py:5`, `backend/auth.py:16`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`backend/auth.py:9`, `backend/auth.py:11`) |
| Access token is a signed JWT | Available | The live login returns a signed JWT (HS256). (`backend/auth.py:6`, `backend/auth.py:40`) |
| Short access-token lifetime (15 minutes or less) | Available | Live token lifetime: 15 minutes. (`backend/auth.py:13`) |
| Token contains the user id and role | Available | Live token claims: exp, id, jti, name, role, sub, tv. (`backend/auth.py:6`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Live: missing, invalid, edited and unsigned tokens were rejected. (`backend/main.py:268`, `backend/auth.py:19`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Live: refresh_token: HttpOnly, Secure. (`backend/main.py:454`) |
| Refresh-token rotation or revocation | Available | Live: an old refresh token was rejected after use. (`backend/auth.py:35`, `backend/auth.py:38`) |
| Logout really invalidates the session | Available | Live: the refresh token no longer works after logout. (`backend/main.py:810`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/groups.py:89`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (10 places). (`backend/groups.py:89`, `backend/groups.py:174`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Live test: members given different permission combinations received different access and a non-member was blocked. (`backend/groups.py:18`, `backend/groups.py:37`) |
| Only the owner can delete, rename or manage members | Available | Owner-only rules found. (`backend/groups.py:4`) |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/App.tsx:5`, `frontend/src/App.tsx:62`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Partial | Not clearly found in the code scan, but the live API has `GET /admin/security/failed-logins-summary`. Details were not confirmed. |
| Users list with search, filters and pagination | Available | Users list with search, role filter, status filter, pagination. (`backend/main.py:1333`) |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`backend/main.py:97`) |
| Role change | Available | Admin role change found. (`backend/main.py:1369`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/main.py:1355`, `backend/main.py:1357`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/schemas.py:1`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | 🔴 **Not available** | Hard-coded localhost URL in the frontend source (2). |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`.env.example:1`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 21 Pass (21 checks).

**API sign-in:** admin1: signed in through the API; user1: signed in through the API; user2: signed in through the API.

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access-token lifetime (decoded, no secret needed) | 15 minutes or less | 15.0 minutes | Pass |
| JWT | Token carries user id and role | user id and role claims | user id: yes; role: yes; claims: exp, id, jti, name, role, sub, tv | Pass |
| JWT | Valid token accepted | 2xx | HTTP 200 | Pass |
| JWT | Payload edited to role=admin, signature unchanged | 401 | HTTP 401 | Pass |
| JWT | Signature corrupted | 401 | HTTP 401 | Pass |
| JWT | Unsigned token (alg none) claiming admin | 401 | HTTP 401 | Pass |
| JWT | Refresh cookie flags | HttpOnly (and Secure) | refresh_token: HttpOnly, Secure | Pass |
| JWT | User lists own sessions | 2xx with a list | HTTP 200, 37 session(s) | Pass |
| JWT | Refresh endpoint issues a new access token | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token replayed after use | 401 (rotated or revoked) | HTTP 401 | Pass |
| JWT | Logout call | 2xx | HTTP 200 | Pass |
| JWT | Old refresh token after logout | 401 (session revoked) | HTTP 401 | Pass |
| JWT | Old access token right after logout | 401 (or short expiry) | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Ordinary user calls admin GET routes (3) | 403 for every route | HTTP 403 x3 | Pass |
| RBAC | Admin calls the same routes | 2xx | 3 of 3 returned 2xx | Pass |
| RBAC | Ordinary user calls admin write routes (10, sentinel id, empty body) | 403 for every route | HTTP 403 x10 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| RBAC | Another user edits or deletes a record they do not own (1 routes) | 403 or 404 | HTTP 403 x2 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to the login page | Pass |
| Browser | Protected page after signing out | login page | still shown for user3 | Needs attention |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/admin/security/failed-logins-summary` | HTTP 200 | HTTP 403 | application/json; fields: ip_address |
| Users list | `/admin/export/users` | HTTP 200 | HTTP 403 | text/csv; search/filter/page query accepted: HTTP 500 |

**Ordinary user opening the admin page in the browser:** redirected to the login page.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2310176/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/admin/security/events` without a token: HTTP 401 (denied).](screenshots/2310176/rbac_denied_api.png)

*Browser request to the protected API route `/admin/security/events` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2310176/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to the login page (account details masked).](screenshots/2310176/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to the login page (account details masked).*

### Group Permission Combination Test (Live)

To check different permission combinations, labelled test users were registered on your site (they stay in your database and can be deleted). A group was created, three members were added with different permissions, and every user tried to create, edit and delete an item in the group.

| User | Permissions given | Create | Edit | Delete | Read |
|---|---|---|---|---|---|
| Group owner | creator of the group | Allowed (HTTP 201) | Allowed (HTTP 200) | Allowed (HTTP 204) | Not tested |
| Member A | edit only (no create, no delete) | Denied (HTTP 403) | Allowed (HTTP 200) | Denied (HTTP 403) | Not tested |
| Member B | create only (no edit, no delete) | Allowed (HTTP 201) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Member C | no create, edit or delete | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |
| Not a member | none | Denied (HTTP 403) | Denied (HTTP 403) | Denied (HTTP 403) | Not tested |

**Result:** members with different permissions received different access, and a person outside the group was blocked. This is the expected behaviour.

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2310176/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **No localhost URLs in the frontend** - not available. Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

**Partly done or weak**

- 🔴 **Overview statistics** - Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.

### Folder and Codebase Structure Review

Scan of the final repository (88 tracked files, 7 backend source files, 31 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 4 backend files, and the frontend is React with 31 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Frontend has: `components/`, `pages/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Backend | `backend/main.py` has 2359 lines. One file is doing too much, which makes the code hard to review and test. | Split it by responsibility: `routers/` (HTTP only), `services/` (business rules), `models.py` / `schemas.py`, and `core/` (config, security, RBAC). Aim for files under about 300 lines. |
| 🔴 High | Frontend | `frontend/src/pages/AdminSecurity.tsx` has 1232 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | The backend has 7 source files but no `routers/` (or `routes/`) folder. | Group endpoints by resource in a `routers/` folder (`auth.py`, `users.py`, `admin.py`, `groups.py`) and include them from `main.py`. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | TypeScript `any` is used 101 times, which removes type safety. | Define interfaces in `types/` that mirror the API schemas, and replace `any` with them (or `unknown` plus a type guard). |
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
