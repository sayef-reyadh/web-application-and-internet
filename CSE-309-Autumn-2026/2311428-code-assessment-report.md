# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2311428 |
| **Name** | Tawhid Bin Muslim |
| **Section** | Section 5 |
| **Project (repository name)** | 2311428_ |
| **Total marks out of 40** | **28** |
| **Repository** | [https://github.com/Tawhid-Bin-Moslim/2311428_](https://github.com/Tawhid-Bin-Moslim/2311428_) |
| **Frontend** | [https://2311428.vercel.app/](https://2311428.vercel.app/) |
| **API documentation** | [https://two311428.onrender.com/docs [My backend on render]](https://two311428.onrender.com/docs [My backend on render]) |
| **Reviewed commit** | [985e3d9](https://github.com/Tawhid-Bin-Moslim/2311428_/commit/985e3d99cf21c41158f3502639d7f4d73420639c) |

## Marks Overview

Your total is **28 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 8 | $\color{red}{\textbf{-2}}$ |
| Authentication and JWT | 5 | 1.75 | $\color{red}{\textbf{-3.25}}$ |
| RBAC and group permissions | 5 | 2 | $\color{red}{\textbf{-3}}$ |
| Security and admin | 5 | 4.75 | $\color{red}{\textbf{-0.25}}$ |
| Code quality and organization | 5 | 4.5 | $\color{red}{\textbf{-0.5}}$ |
| **Implementation (out of 30)** | **30** | **21** | $\color{red}{\textbf{-9}}$ |
| **Code defense viva (out of 10)** (original 5, grace +1) | **10** | **6** | $\color{red}{\textbf{-4}}$ |
| Grace marks added to the final project | - | +1 | - |
| **Total final project** | **40** | **28** | $\color{red}{\textbf{-12}}$ |

Grace marks: **+1** marks were added to your final project marks as grace (to move you across a grade boundary). They are included in your total of 28 out of 40.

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

### Authentication and JWT: 1.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 1 | $\color{red}{\textbf{-0.25}}$ | Access-token lifetime in code: 30 minutes. Token decoded in a dependency and rejected with 401. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | No refresh-token flow found. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | No refresh flow, so nothing to rotate or revoke. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |

### RBAC and group permissions: 2 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 2 | - | Full marks. |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 0 | $\color{red}{\textbf{-2}}$ | No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0 | $\color{red}{\textbf{-1}}$ | No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |

### Security and admin: 4.75 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 0.5 | $\color{red}{\textbf{-0.75}}$ | Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 1.25 | - | Full marks. |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 1.25 | - | Full marks. |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.5 | - | Marks carried over from the earlier assessment. |

### Code quality and organization: 4.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 1 | - | Full marks. |
| Frontend components, pages and API handling are organized coherently | 1 | 1 | - | Full marks. |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | README run instructions not found. Document how to install and run the project, including environment variables. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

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

FastAPI backend (31 Python files, 4 module groups); frontend with 40 source files; frontend folders: auth, components, context, layouts, pages, services, types.

Strong areas in the reviewed evidence: api documentation and live api contract, live authentication and role denial, server-side role checks, admin safeguards, secrets.

## Findings

- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Admin features:** Admin routes exist with overview/statistics absent and filters absent. Provide admin overview, statistics and filtered user lists behind server-side role checks.
- 🔴 **Run documentation:** README run instructions not found. Document how to install and run the project, including environment variables.
- 🔴 **Salt and pepper password storage:** A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Access tokens:** Access-token lifetime in code: 30 minutes. Token decoded in a dependency and rejected with 401. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request.
- 🔴 **Refresh tokens:** No refresh-token flow found. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** No refresh flow, so nothing to rotate or revoke. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Group access types (create, edit, delete combinations):** No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- 🔴 **Group owner and nonmember isolation:** No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Document how to install and run the project, including environment variables.
- Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 5 logged in; 2 admin account(s) reached the admin check and 3 ordinary account(s) were denied. Frontend: HTTP 200.
- All five submitted accounts logged in using the roles and login IDs in the assessed report. Both admins reached the selected admin endpoint; the manager and two resident accounts were denied.
- Altered JWT signatures were rejected. The resident-specific occupancy endpoint is not a general current-user check for admins or managers.
- Ownership and group write permissions were not verified.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 5 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.

### Retest After Your Email (2 Dec 2026)

You emailed that all four manual login attempts succeeded. The login needs a role, a user ID (or flat number), the email and the password, which the generic test could not fill, so the accounts were retried manually.

- **Retest result:** 5 of 5 demo accounts signed in through the browser (22 pages opened).
- **Ordinary user opening an admin page:** blocked or not found.
- **Marks:** the live-testing, JWT, RBAC and admin parts were reassessed with these accounts; see the end-to-end sections below.
- **No mistake in the submission:** the accounts were correct; only the automated test could not fill this login form. No deduction applies.

**Manual browser sign-in as admin1: role "Administrator", ID and email from the submission form (account details masked): signed in.**

![Manual browser sign-in as admin1: role "Administrator", ID and email from the submission form (account details masked): signed in.](screenshots/2311428/manual_login_admin1.png)

**Manual browser sign-in as admin2: role "Administrator", ID and email from the submission form (account details masked): signed in.**

![Manual browser sign-in as admin2: role "Administrator", ID and email from the submission form (account details masked): signed in.](screenshots/2311428/manual_login_admin2.png)

**Manual browser sign-in as user1: role "Building Manager", ID and email from the submission form (account details masked): signed in.**

![Manual browser sign-in as user1: role "Building Manager", ID and email from the submission form (account details masked): signed in.](screenshots/2311428/manual_login_user1.png)

**Manual browser sign-in as user2: role "Resident", ID and email from the submission form (account details masked): signed in.**

![Manual browser sign-in as user2: role "Resident", ID and email from the submission form (account details masked): signed in.](screenshots/2311428/manual_login_user2.png)

**Manual browser sign-in as user3: role "Resident", ID and email from the submission form (account details masked): signed in.**

![Manual browser sign-in as user3: role "Resident", ID and email from the submission form (account details masked): signed in.](screenshots/2311428/manual_login_user3.png)

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 5 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Not tested or inconclusive | No usable sign-up form was found by the test. |
| API record tests | Could not run (API login failed for user1 and admin1) | No usable API schema or login. |
| Pages opened after sign-in | 22 pages, 0 with server errors | Pages should load without failed API calls. |
| Ordinary user opens an admin page | blocked or not found | Ordinary users must not see admin data. |
| Sign out | protected page after sign-out: blocked; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2311428/evidence_home.png)

*Public home page of the deployed site.*

**Guidance**

- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 13 Available, 5 Partial, 9 Not available (27 items).

**Not available (required items):** Server-side pepper from an environment variable; httpOnly refresh cookie or hashed server-side refresh token; Refresh-token rotation or revocation; Logout really invalidates the session; Only the owner can delete, rename or manage members; Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server; Overview statistics; Ban and unban with a reason; README lists test account IDs and roles (no passwords).

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | Available | argon2/bcrypt hashing found. (`backend/security.py:5`) |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | Available | A unique random salt is added to every password hash (automatic in bcrypt, argon2 and werkzeug). (`backend/security.py:5`) |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Available | Signed JWT access tokens are created. (`backend/security.py:4`, `backend/security.py:53`) |
| Short access-token lifetime (15 minutes or less) | Partial | Access-token lifetime in code: 30 minutes. (`backend/security.py:46`) |
| Token contains the user id and role | Partial | Token payload has user id not found and role not found. (`backend/security.py:4`) |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | Available | Token decoded in a dependency and rejected with 401. (`backend/security.py:57`, `backend/dependencies.py:3`) |
| httpOnly refresh cookie or hashed server-side refresh token | 🔴 **Not available** | No refresh-token flow found. |
| Refresh-token rotation or revocation | 🔴 **Not available** | No refresh flow, so nothing to rotate or revoke. |
| Logout really invalidates the session | 🔴 **Not available** | No logout route found (a client-side clear is not a real logout). |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/routers/users.py:66`) |
| Admin-only access is checked on the server | Available | Admin-only access is checked on the server (34 places). (`backend/dependencies.py:136`, `backend/routers/buildings.py:6`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | 🔴 **Not available** | No group feature with different member permissions found. |
| Only the owner can delete, rename or manage members | 🔴 **Not available** | No group to apply owner-only rules to. |
| Frontend route guards and role-based menus | Available | Route guards and role-based menus found. (`frontend/src/components/occupancies/RoleManagementSection.tsx:495`, `frontend/src/components/layout/Sidebar.tsx:75`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | 🔴 **Not available** | No admin overview statistics found. |
| Users list with search, filters and pagination | Partial | Users list found, but no search, role/status filters or pagination. Live API route: `GET /api/admin/users`. (`backend/routers/users.py:19`) |
| Ban and unban with a reason | 🔴 **Not available** | No admin ban/unban found. |
| Role change | Available | Admin role change found. (`backend/routers/users.py:45`) |
| Admin cannot change their own role or ban another admin | Available | Admin safety rules (own role / banning another admin) found. (`backend/schemas/users.py:43`, `backend/schemas/users.py:54`) |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/schemas/announcements.py:5`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`README.md:79`) |
| README lists test account IDs and roles (no passwords) | 🔴 **Not available** | README does not list the demo admins and users. |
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
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Ordinary user opens the admin page | redirect to login or an access-denied page | blocked or not found | Pass |
| Browser | Protected page after signing out | login page | login required | Pass |

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Users list | `/api/admin/users` | HTTP not run | HTTP not run |  |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2311428/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

### Group Permission Combination Test (Live)

The live group permission test could not run: no group or team feature with member routes was found in the API schema. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 0 of 5 submitted accounts signed in (could not sign in: admin1, admin2, user1, user2, user3).
- **Pages that mention groups, teams, members, roles or permissions:** none were found in the navigation.
- **API:** not run (fewer than two submitted accounts could sign in through the API).
- **Group permissions:** not testable live (no group or team feature with member routes was found in the API schema).
- **Code review:** roles in code: building_manager, admin, resident, _; role-based checks found in 18 place(s).

### Screenshots of Issues and Failures

The live tests recorded no failure or attention-level result, so there is nothing to show here.

### Mistakes and Improvement Areas

**Required items that are not available**

- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - not available. Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - not available. Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Logout really invalidates the session** - not available. On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Only the owner can delete, rename or manage members** - not available. Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - not available. Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Overview statistics** - not available. Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Ban and unban with a reason** - not available. Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **README lists test account IDs and roles (no passwords)** - not available. List the demo account IDs and roles (2 admins, 3 users) and the mixed-permission group in the README; put passwords only in the form and the PDF.

**Partly done or weak**

- 🔴 **Short access-token lifetime (15 minutes or less)** - Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Token contains the user id and role** - Put the user id (`sub`) and the role in the token payload, and still reload the user from the database on each request so role changes and bans apply immediately.
- 🔴 **Users list with search, filters and pagination** - Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (108 tracked files, 31 backend source files, 39 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 22 backend files, and the frontend is React with 39 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**What is already good**

- Backend is split into: `routers/`, `schemas/`, `services/`.
- Frontend has: `components/`, `context/`, `layouts/`, `pages/`, `routes/`, `services/`, `types/`.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 High | Frontend | `frontend/src/components/occupancies/RoleManagementSection.tsx` has 1013 lines. Large components are hard to maintain and to explain. | Split pages into smaller components (`components/`), move data fetching into hooks (`hooks/`) and API calls into `api/`. |
| 🔴 Medium | Backend | `backend/services/role_management.py` has 595 lines and is growing into a monolith. | Move related endpoints and helpers into their own modules before it grows further. |
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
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
