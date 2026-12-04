# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2222122 |
| **Name** | Ashiqur Rahman Sajid |
| **Section** | Section 5 |
| **Project (repository name)** | Hotel-WEB-application |
| **Total marks out of 40** | **32.75** |
| **Repository** | [https://github.com/ashiq547/Hotel-WEB-application](https://github.com/ashiq547/Hotel-WEB-application) |
| **Frontend** | [https://hotel-web-application-one.vercel.app/](https://hotel-web-application-one.vercel.app/) |
| **API documentation** | [https://hotel-api-pearl.vercel.app/docs](https://hotel-api-pearl.vercel.app/docs) |
| **Reviewed commit** | [54fa082](https://github.com/ashiq547/Hotel-WEB-application/commit/54fa082c66b706755b554adf1221f4784d7076f6) |

## Marks Overview

Your total is **32.75 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8 | $\color{red}{\textbf{-2}}$ |
| Authentication and JWT | 5 | 5 | - |
| RBAC and group permissions | 5 | 3.75 | $\color{red}{\textbf{-1.25}}$ |
| Security and admin | 5 | 5 | - |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **26.25** | $\color{red}{\textbf{-3.75}}$ |
| **Code defense viva (out of 10)** (original 4, grace +1.5) | **10** | **5.5** | $\color{red}{\textbf{-4.5}}$ |
| Grace marks added to the final project | - | +1 | - |
| **Total final project** | **40** | **32.75** | $\color{red}{\textbf{-7.25}}$ |

Grace marks: **+1** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 32.75 out of 40.

Mid-term grace: **+5** marks were added to your mid-term project assessment as grace. This is part of your course total and not of the final project marks above.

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
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 1.25 | - | Full marks. |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 1.25 | - | Full marks. |

### RBAC and group permissions: 3.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 1.25 | $\color{red}{\textbf{-0.75}}$ | Admin-only access is checked on the server (1 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 2 | - | Full marks. |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |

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
| Backend routes, services, models and security logic are organized coherently | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Backend responsibilities use 2 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 1 | - | Full marks. |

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

FastAPI backend (11 Python files, 2 module groups); frontend with 33 source files; frontend folders: components, context, pages, services, types, utils.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, password storage and login, refresh, logout and revocation.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Backend module structure:** Backend responsibilities use 2 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Admin role enforced on the server:** Admin-only access is checked on the server (1 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403.
- 🔴 **Group owner and nonmember isolation:** Owner-only delete/rename/manage-members rules not clearly found. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Store the role in the database and protect every admin route on the server so ordinary users get 403.
- Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 2 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.
- **Issue:** Login with the submitted credentials was rejected for admin1(HTTP 401), admin2(HTTP 401), user3(HTTP 401).
- Horizontal overflow on 390px mobile viewport.

### Login Combinations Retried

- **Submitted accounts retried:** each failing account was retried with the ID as submitted, trimmed, lower-cased, email-only and local-part forms, the password with labels or quotes removed, and with the ID and password fields swapped.
  - user1, user2: logged in with formatting variant.
- **Extra accounts listed in the form:** 1 tried, 0 signed in.

### Report Link Correction After Your Email (2 Dec 2026)

You emailed that you had submitted a YouTube tutorial link instead of the FINAL_REPORT.md link and sent the correct GitHub link. The faculty record and the student form now hold it, and the Markdown report was assessed from that file.

- 🔴 **No marks were deducted for this mistake, but 1.5 marks were supposed to be deducted.** Under the course rule, a wrong report submission that is later corrected by email costs 1.5 marks. This was waived as a one-time decision, so nothing is applied to your marks. Please check every submitted link before submitting. In another course, or in a job or career opportunity, a wrong submission may not be forgiven.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 2 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| API record tests | Could not run (API login failed for user1 and admin1) | No usable API schema or login. |
| Read-only API sweep (GET routes) | 24 routes checked, 0 server errors | No GET route should crash. |
| Pages opened after sign-in | 12 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | Horizontal scrolling appears | Pages should fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2222122/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo ordinary user (account details masked).](screenshots/2222122/evidence_user.png)

*Landing page after signing in as a demo ordinary user (account details masked).*

![A second page opened as the demo ordinary user.](screenshots/2222122/evidence_user_page2.png)

*A second page opened as the demo ordinary user.*

**Guidance**

- Make every submitted demo ID and password work on the live site, and re-enter any value that was rejected.
- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- Fix the mobile layout so nothing is wider than the screen (use responsive widths and wrapping).
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 19 Available, 5 Partial, 3 Not available (27 items).

**Not available (required items):** Users list with search, filters and pagination; Role change; No localhost URLs in the frontend.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`server/security.py:1`, `server/security.py:9`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`server/security.py:1`, `server/security.py:9`) |
| Server-side pepper from an environment variable | Available | Pepper found and read from configuration. (`server/db.py:12`, `server/security.py:16`) |
| Access token is a signed JWT | Available | Signed JWT access tokens are created. (`server/security.py:10`, `server/security.py:56`) |
| Short access-token lifetime (15 minutes or less) | Partial | Access-token lifetime could not be read from the code. |
| Token contains the user id and role | Available | Token payload has user id yes and role yes. (`server/security.py:10`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Token decoded in a dependency and rejected with 401. (`server/security.py:113`, `server/security.py:33`) |
| httpOnly refresh cookie or hashed server-side refresh token | Available | Refresh token in an httpOnly cookie. (`server/security.py:186`) |
| Refresh-token rotation or revocation | Available | Rotation or revocation logic found. (`server/admin_api.py:12`, `server/admin_api.py:96`) |
| Logout really invalidates the session | Available | Logout invalidates the session on the server. (`server/auth_api.py:73`) |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`server/api.py:107`) |
| Admin-only access is checked on the server | Partial | Admin-only access is checked on the server (1 places). (`server/api.py:569`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | Available | Member permission combinations (editor, member, owner, viewer) are defined and enforced in 4 place(s). The frontend shows the member permissions. (`server/groups.py:33`, `server/groups.py:51`) |
| Only the owner can delete, rename or manage members | Partial | Owner-only delete/rename/manage-members rules not clearly found. |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`client/src/App.tsx:26`, `client/src/App.tsx:36`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Available | Admin overview/statistics endpoint found. (`server/admin_api.py:62`) |
| Users list with search, filters and pagination | 🔴 **Not available** | No admin users list found. |
| Ban and unban with a reason | Available | Ban and unban with a reason found. (`server/admin_api.py:9`) |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`server/api.py:91`, `server/api.py:572`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Partial | Pydantic models exist but few validation rules were found. (`server/admin_api.py:113`) |
| Consistent error responses, no stack traces to the client | Available | A global exception handler is registered and no raw exception text is returned. (`server/app.py:20`) |
| No secrets in the repository (only .env.example) | Available | No secrets found and .env.example is present. (`server/.env.example`) |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | 🔴 **Not available** | Hard-coded localhost URL in the frontend source (1). |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:69`) |
| README lists test account IDs and roles (no passwords) | Partial | README lists demo accounts, but also shows passwords (they belong only in the form and PDF). (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 5 Pass (5 checks).

**API sign-in:** admin1: could not sign in (the login request format is not supported by the generic test); user1: could not sign in (the login request format is not supported by the generic test); user2: could not sign in (the login request format is not supported by the generic test).

*No account could sign in through the API, so only anonymous checks were run.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 400 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | redirected to / | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/overview` | HTTP not run | HTTP not run |  |

**Ordinary user opening the admin page in the browser:** redirected to /.

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2222122/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).](screenshots/2222122/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/overview` without a token: HTTP 401 (denied).*

![The live API documentation page (endpoints available for the auth and admin features).](screenshots/2222122/rbac_api_docs.png)

*The live API documentation page (endpoints available for the auth and admin features).*

![Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).](screenshots/2222122/rbac_user_admin_ui.png)

*Signed in as a demo ordinary user and opened the admin page `/admin`: redirected to / (account details masked).*

### Group Permission Combination Test (Live)

The live group permission test could not run: could not register test users (no sign-up route). The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 2 of 5 submitted accounts signed in (could not sign in: admin1, admin2, user3).
- **Pages that mention groups, teams, members, roles or permissions:** `/`, `/booking-groups`, `/guest-dashboard`, `/hotels`, `/login`, `/profile`.
- **API:** not run (fewer than two submitted accounts could sign in through the API).
- **Group permissions:** not testable live (could not register test users (no sign-up route); the submitted demo accounts could not be used either).
- **Code review:** roles in code: admin, user, member, manager, banned; role-based checks found in 1 place(s).

![user1 view of /guest-dashboard](screenshots/2222122/hand_ui_user1_1.png)

![user1 view of /](screenshots/2222122/hand_ui_user1_2.png)

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Sign-in with the submitted admin1 credentials was rejected (HTTP 401): "{"error":"Invalid credentials"}" (account details masked).](screenshots/2222122/issue_login_1.png)

*Sign-in with the submitted admin1 credentials was rejected (HTTP 401): "{"error":"Invalid credentials"}" (account details masked).*

![Sign-in with the submitted admin2 credentials was rejected (HTTP 401): "{"error":"Invalid credentials"}" (account details masked).](screenshots/2222122/issue_login_2.png)

*Sign-in with the submitted admin2 credentials was rejected (HTTP 401): "{"error":"Invalid credentials"}" (account details masked).*

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **Users list with search, filters and pagination** - not available. Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.
- 🔴 **No localhost URLs in the frontend** - not available. Read the API base URL from `import.meta.env.VITE_API_URL` and set it on Vercel; avoid hard-coded localhost URLs.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Only the owner can delete, rename or manage members** - Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Admin-only access is checked on the server** - Protect every admin route with one server-side check (for example a `require_admin` dependency) so ordinary users get 403.
- 🔴 **Input validation** - Use Pydantic models with `Field` constraints and `EmailStr`, and answer invalid input with 422.
- 🔴 **README lists test account IDs and roles (no passwords)** - List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

### Folder and Codebase Structure Review

Scan of the final repository (77 tracked files, 10 backend source files, 30 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 7 backend files, and the frontend is React with 31 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Frontend has: `components/`, `context/`, `pages/`, `services/`, `types/`, `utils/`.
- `.env.example` is present and no secrets were found.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | `server/api.py` has 606 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | Route handlers talk to the database directly (53 queries in routers) and there is no `services/` or `repositories/` layer. | Keep routers thin: validate input, call a service function, return a response. Put queries and business rules in `services/` or `repositories/` so RBAC and ownership rules live in one place and can be unit-tested. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Frontend | `client/src/pages/GuestDashboardPage.tsx` has 729 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Frontend | TypeScript `any` is used 42 times, which removes type safety. | Define interfaces in `types/` that mirror the API schemas, and replace `any` with them (or `unknown` plus a type guard). |
| Low | Repository | File names with spaces: `Hotel-Management-Database-System ERD.drawio` and 1 more. | Use lowercase names with hyphens or underscores (for example `final-report.md`); spaces break scripts and links. |
| Low | Repository | Loose files at the repository root: `Hotel-Management-Database-System ERD.drawio`, `Hotel_Management_System.sql`. | Keep the root for README, license, config files and the top-level folders. Put reports, screenshots and notes in `docs/`. |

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
