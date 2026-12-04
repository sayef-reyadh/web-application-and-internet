# Code Assessment Report

## Assessment Rubric

The entire final project is 40 marks. The criteria are in the [assessment rubric](RUBRICS/FINAL_PROJECT_ASSESSMENT_RUBRIC.md). Your total marks out of 40 is shown below; the [Marks Overview](#marks-overview) gives your marks for each criterion, where marks were lost and why.

| Item | Details |
|---|---|
| **Student ID** | 2230673 |
| **Name** | Tousif Rahman |
| **Section** | Section 6 |
| **Project (repository name)** | BookHeven |
| **Total marks out of 40** | **28** |
| **Repository** | [https://github.com/tousif176/BookHeven](https://github.com/tousif176/BookHeven) |
| **Frontend** | [https://bookheven.vercel.app/#home](https://bookheven.vercel.app/#home) |
| **API documentation** | NA |
| **Reviewed commit** | [fdfe6f5](https://github.com/tousif176/BookHeven/commit/fdfe6f515e62c544ad68e23e4fe2a716424ecdcd) |

## Marks Overview

Your total is **28 out of 40**. This overview shows your marks for every criterion of the rubric, where marks were lost and why. The sections named in each row hold the evidence.

| Part | Maximum | Obtained | Marks lost |
|---|---:|---:|---:|
| Live testing | 10 | 7.5 | $\color{red}{\textbf{-2.5}}$ |
| Authentication and JWT | 5 | 1.25 | $\color{red}{\textbf{-3.75}}$ |
| RBAC and group permissions | 5 | 1.5 | $\color{red}{\textbf{-3.5}}$ |
| Security and admin | 5 | 3.5 | $\color{red}{\textbf{-1.5}}$ |
| Code quality and organization | 5 | 3 | $\color{red}{\textbf{-2}}$ |
| 🔴 Approved penalty | - | $\color{red}{\textbf{-2}}$ | $\color{red}{\textbf{-2}}$ |
| **Implementation (out of 30)** | **30** | **14.75** | $\color{red}{\textbf{-15.25}}$ |
| **Code defense viva (out of 10)** | **10** | **0** | $\color{red}{\textbf{-10}}$ |
| Grace marks added to the final project | - | +13.25 | - |
| **Total final project** | **40** | **28** | $\color{red}{\textbf{-12}}$ |

🔴 $\color{red}{\textbf{Penalty: 2 marks were deducted out of the 30 implementation marks.}}$ The final submission uses a different repository from the mid-assessment repository, so the assessed codebase was replaced (approved penalty).

Grace marks: **+13.25** marks were added to your final project marks as grace (so that you pass the course). They are included in your total of 28 out of 40.

### Live testing: 7.5 out of 10

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 | 2 | - | Full marks. |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 | 2 | - | Full marks. |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 | 2 | - | Full marks. Grace: 1.5 marks were restored because a problem with the submitted demo accounts (banned, invalid or rejected logins) is a submission mistake and is not deducted. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck). |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 | 0.5 | $\color{red}{\textbf{-1.5}}$ | Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Data persists across reloads or sessions | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |
| Loading, error and empty states are usable during the tested workflows | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen. See: [Browser End-to-End Recheck](#browser-end-to-end-recheck), [Live Security Recheck](#live-security-recheck), [Findings](#findings). |

### Authentication and JWT: 1.25 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | No password salt found. No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | No token lifetime found. No token verification found. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 | 0 | $\color{red}{\textbf{-1.25}}$ | Refresh exists but no rotation or revocation found. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [RBAC and JWT Test Results (Live API)](#rbac-and-jwt-test-results-live-api), [Findings](#findings). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.75 | - | Marks carried over from the earlier assessment. |

### RBAC and group permissions: 1.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 | 1.25 | $\color{red}{\textbf{-0.75}}$ | Admin-only access is checked on the server (1 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 | 0 | $\color{red}{\textbf{-2}}$ | No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 | 0 | $\color{red}{\textbf{-1}}$ | No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group. See: [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Group Permission Combination Test (Live)](#group-permission-combination-test-live), [Hand Test of Roles and Access (Browser, API, Code)](#hand-test-of-roles-and-access-browser-api-code). |
| Credit retained from the earlier assessment (the area total never exceeds its maximum) | - | +0.25 | - | Marks carried over from the earlier assessment. |

### Security and admin: 3.5 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Admin dashboard presents useful overview and filtered user/content information | 1.25 | 1.25 | - | Full marks. |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 | 0.25 | $\color{red}{\textbf{-1}}$ | Admin routes exist but explicit ban/role-change safeguards were not found. Prevent admins from banning themselves or other admins. See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |
| Input validation and safe errors are implemented | 1.25 | 1.25 | - | Full marks. |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 | 0.75 | $\color{red}{\textbf{-0.5}}$ | Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys). See: [Findings](#findings), [JWT and RBAC Requirement Alignment](#jwt-and-rbac-requirement-alignment), [Mistakes and Improvement Areas](#mistakes-and-improvement-areas). |

### Code quality and organization: 3 out of 5

| Criterion | Maximum | Obtained | Marks lost | Why marks were not awarded, and details |
|---|---:|---:|---:|---|
| Frontend and backend responsibilities are separated | 1 | 1 | - | Full marks. |
| Backend routes, services, models and security logic are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Backend responsibilities use 0 separated module groups (routes, services, models, schemas, security). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Frontend components, pages and API handling are organized coherently | 1 | 0.25 | $\color{red}{\textbf{-0.75}}$ | Frontend sources use 0 organizational folders (none). See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |
| Naming, structure and error handling make the implementation maintainable | 1 | 1 | - | Full marks. |
| Project setup and run instructions are clear and reproducible | 1 | 0.5 | $\color{red}{\textbf{-0.5}}$ | README run instructions not found. Document how to install and run the project, including environment variables. See: [Folder and Codebase Structure Review](#folder-and-codebase-structure-review), [Findings](#findings). |

### Code defense viva: 0 out of 10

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

FastAPI backend (1 Python files, 0 module groups); frontend with 3 source files.

Strong areas in the reviewed evidence: api documentation and live api contract, admin features, frontend/backend separation.

## Findings

- 🔴 The final submission uses a different repository from the mid-assessment repository; $\color{red}{\textbf{-2 marks deducted out of the 30 implementation marks}}$ for replacing the assessed codebase.
- 🔴 **Frontend deployment:** The submitted frontend responded (HTTP 200); responsive and deep-link behavior were not fully tested. Confirm the deployed frontend loads on a clean browser session, supports deep links and does not depend on local state.
- 🔴 **Live authentication and role denial:** 1 of 5 submitted accounts logged in; no comparable admin-versus-user check was recorded. Make every submitted demo account log in on the deployed system. No marks were deducted for this submission mistake; grace marks were given.
- 🔴 **Core workflow behavior:** Authenticated API access was observed; complete domain workflows were not verified end to end. Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- 🔴 **Persistence:** Database-backed responses were observed; persistence across restarts was not independently verified. Verify that data survives a redeploy or restart and document the production database setup.
- 🔴 **Loading and error states:** Frontend loading/error handling exists; live coverage of all states is incomplete. Show loading, empty, error and unauthorized states for every network-dependent screen.
- 🔴 **Admin safeguards:** Admin routes exist but explicit ban/role-change safeguards were not found. Prevent admins from banning themselves or other admins.
- 🔴 **Secrets:** Secrets use development fallbacks. Require production secrets from environment variables (no fallback keys).
- 🔴 **Backend module structure:** Backend responsibilities use 0 separated module groups (routes, services, models, schemas, security). Split backend code into routes, services, models, schemas and security modules.
- 🔴 **Frontend organization:** Frontend sources use 0 organizational folders (none). Organize frontend code into components, services, types and pages/utilities.
- 🔴 **Run documentation:** README run instructions not found. Document how to install and run the project, including environment variables.
- 🔴 **Salt and pepper password storage:** No password salt found. No server-side pepper found. Use bcrypt or argon2 with a unique salt per password and add a server-side pepper from an environment variable, applied before hashing.
- 🔴 **Access tokens:** No token lifetime found. No token verification found. Issue a signed JWT with user id and role claims and a lifetime of 15 minutes or less, and verify the signature and expiry on every protected request.
- 🔴 **Refresh tokens:** A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. Issue a refresh token that works and keep it in an httpOnly cookie or as a hashed value in the database, never in localStorage.
- 🔴 **Refresh token invocation (rotation, reuse rejection, logout):** Refresh exists but no rotation or revocation found. No logout route found (a client-side clear is not a real logout). Rotate the refresh token on every use, reject a reused token and revoke it on logout.
- 🔴 **Admin role enforced on the server:** Admin-only access is checked on the server (1 places). A role field is stored on the user model. Store the role in the database and protect every admin route on the server so ordinary users get 403.
- 🔴 **Group access types (create, edit, delete combinations):** No group feature with different member permissions found. Give each group member its own permissions (for example create, edit and delete, or viewer, editor and manager roles), let the owner choose them, and check them in every group endpoint so one member can edit but not create or delete.
- 🔴 **Group owner and nonmember isolation:** No group to apply owner-only rules to. Allow member management only for the group owner and return 403 or 404 to nonmembers of a group.

## Future Scope

- Exercise each domain workflow end to end with separate accounts (create, read, update, delete) and fix server errors before submission.
- Make every submitted demo account log in on the deployed system.
- Document how to install and run the project, including environment variables.

## Detailed Feedback

This is one overall assessment out of 40, scored against the rubric using the repository at the reviewed commit and the submitted live deployment. 🔴 $\color{red}{\textbf{Deduction: an approved implementation penalty of 2 marks, out of the 30 implementation marks, is already included in the total.}}$ No component-level marks are disclosed here.

## Live Security Recheck

- Submitted accounts: 1 logged in; 1 admin account(s) reached the admin check and 0 ordinary account(s) were denied. Frontend: HTTP 200.
- The submitted admin account logged in and reached the admin statistics endpoint.
- The other submitted login attempts returned HTTP 422, so ordinary-user access and ownership boundaries remain unverified.
- This mark is provisional: it is based on static repository evidence at the reviewed commit and the live checks above. Items that could not be verified live were scored conservatively and can be corrected on request with evidence (for example a working deployment or a test).

## Browser End-to-End Recheck

The submitted deployment was retested in a real browser with the submitted demo accounts (login, page navigation, admin-route access by ordinary users, logout) and through the API (create, read, update and delete of labelled test records, and cross-user access attempts).

- 1 of 5 submitted demo accounts logged in through the deployed frontend in a real browser.

### Login Combinations Retried

- **Demo accounts not provided:** the form entries for admin2, user1, user2, user3 were placeholder text (for example "N/A" or "none"), not real accounts. Only 1 of 5 required demo accounts could be tested, so ordinary-user denial, member and nonmember group checks and similar role checks could not be completed. This affects the **Vercel live-testing** part of the implementation mark. Please submit working demo IDs and passwords for every role.

### Sign-Up Retest

Because some submitted demo accounts could not be used, a new ordinary-user sign-up was attempted through the app's own sign-up form with a labelled test email (starting `e2e.audit.`) in a real browser.

- **Sign-up:** did not complete (`POST /api/auth/register` returned HTTP 500 with body `Internal Server Error`).

**Result after submitting the sign-up form.**

![Result after submitting the sign-up form.](screenshots/2230673/signup_result.png)

### Evaluation of Demo Accounts That Did Not Work

Only the admin1 account is a real account; the entries for admin2, user1, user2 and user3 are placeholder text.

- **Unable to verify:** no demo video was provided either, so the affected roles or features could not be checked in any other way.
- **What to send:** working credentials for every role, or a demo video link.

### Test Evidence and Guidance

These tests were run on the deployed site in a real browser and through its API, using the submitted demo accounts (and a labelled test account where noted). Use them to see what works and what to fix before a real release.

| Test | Result | What it tells you |
|---|---|---|
| Browser sign-in with demo accounts | 1 of 5 accounts signed in | Every role you list must work on the live site. |
| User-created test (sign-up with a new account) | Failed (HTTP 500) | Registration crashed or was refused. |
| API record tests | Could not run (no reachable OpenAPI schema) | No usable API schema or login. |
| Pages opened after sign-in | 2 pages, 0 with server errors | Pages should load without failed API calls. |
| Sign out | protected page after sign-out: still shown; old token: rejected or not checked | Signing out should end the session. |
| Phone-width layout (390 px) | No horizontal scrolling | Pages fit a phone screen. |

**Screenshots from the tests** (account details masked)

![Public home page of the deployed site.](screenshots/2230673/evidence_home.png)

*Public home page of the deployed site.*

![Landing page after signing in as a demo admin (account details masked).](screenshots/2230673/evidence_admin.png)

*Landing page after signing in as a demo admin (account details masked).*

**Guidance**

- Make every submitted demo ID and password work on the live site, and re-enter any value that was rejected.
- Fix registration: validate the input, return 4xx for bad data, and never return a server error for a normal sign-up.
- Publish a working API docs URL (for example `/docs` or `/api/docs`) so the API can be tested and reviewed.
- After sign-out, clear the stored token and redirect protected pages to the login page.
- Test with at least two ordinary users and one admin: create, edit, delete, then try the same actions as the other user and confirm they are refused.
- Clean up your own test data, and keep demo accounts working and documented in the submission form.

### JWT and RBAC Requirement Alignment

This compares your project with the assessment rubric. Any RBAC design is accepted as long as roles and group permission combinations are enforced on the server. The status comes from a scan of the final repository, cross-checked against the live API docs and the live tests below. **Not available** means nothing for that item was found by the scan or in the live API; if it exists under another name, it was not recognised.

**Coverage:** 6 Available, 8 Partial, 13 Not available (27 items).

**Not available (required items):** Passwords hashed with argon2 or bcrypt; Server-side pepper from an environment variable; Short access-token lifetime (15 minutes or less); Token contains the user id and role; Token verified on every protected request (401 for missing, invalid, tampered or expired); Logout really invalidates the session; Only the owner can delete, rename or manage members; Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt); Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server; Admin cannot change their own role or ban another admin; Users list with search, filters and pagination; Ban and unban with a reason; Role change.

**Password and token security (salt, pepper, access and refresh tokens)**

| Expected feature | Status | What the scan found |
|---|---|---|
| Passwords hashed with argon2 or bcrypt | 🔴 **Not available** | No argon2/bcrypt password hashing found. |
| Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt) | 🔴 **Not available** | No password salt found. |
| Server-side pepper from an environment variable | 🔴 **Not available** | No server-side pepper found. |
| Access token is a signed JWT | Partial | The live access token is not a three-part JWT. |
| Short access-token lifetime (15 minutes or less) | 🔴 **Not available** | No token lifetime found. |
| Token contains the user id and role | 🔴 **Not available** | No token payload found. |
| Token verified on every protected request (401 for missing, invalid, tampered or expired) | 🔴 **Not available** | No token verification found. |
| httpOnly refresh cookie or hashed server-side refresh token | Partial | A refresh flow exists, but not as an httpOnly cookie or hashed server-side token. (`backend/main.py:172`, `backend/main.py:200`) |
| Refresh-token rotation or revocation | Partial | Refresh exists but no rotation or revocation found. |
| Logout really invalidates the session | 🔴 **Not available** | No logout route found (a client-side clear is not a real logout). |

**RBAC: admin role and group permission combinations**

| Expected feature | Status | What the scan found |
|---|---|---|
| Roles (user, admin) stored in the database | Available | A role field is stored on the user model. (`backend/main.py:24`) |
| Admin-only access is checked on the server | Partial | Admin-only access is checked on the server (1 places). (`backend/main.py:130`) |
| Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server | 🔴 **Not available** | No group feature with different member permissions found. |
| Only the owner can delete, rename or manage members | 🔴 **Not available** | No group to apply owner-only rules to. |
| Frontend route guards and role-based menus | Partial | Only role checks in the UI found. (`frontend/src/App.tsx:42`) |

**Admin features and safeguards**

| Expected feature | Status | What the scan found |
|---|---|---|
| Overview statistics | Partial | Not clearly found in the code scan, but the live API has `GET /api/admin/stats`. Details were not confirmed. |
| Users list with search, filters and pagination | 🔴 **Not available** | No admin users list found. |
| Ban and unban with a reason | 🔴 **Not available** | No admin ban/unban found. |
| Role change | 🔴 **Not available** | No admin role change found. |
| Admin cannot change their own role or ban another admin | 🔴 **Not available** | No rule stopping admins from changing their own role or banning another admin found. |

**Backend quality and security**

| Expected feature | Status | What the scan found |
|---|---|---|
| Input validation | Available | Pydantic validation rules found. (`backend/main.py:7`) |
| Consistent error responses, no stack traces to the client | Partial | No global exception handler found, so unexpected errors fall back to the framework default. |
| No secrets in the repository (only .env.example) | Partial | No secrets found, but there is no .env.example listing the required variables. |

**Live deployment**

| Expected feature | Status | What the scan found |
|---|---|---|
| No localhost URLs in the frontend | Available | No localhost URLs in the frontend source. |
| Hosted database (not a SQLite file) | Available | A hosted SQL driver is configured. (`Doc/BookHaven_Final_Project_Report.docx.md:800`) |
| README lists test account IDs and roles (no passwords) | Available | README lists demo accounts without passwords. (`README.md`) |
| Responsive layout with loading, error and empty states | Available | UI covers: loading, error, empty, responsive. |

### RBAC and JWT Test Results (Live API)

These tests were run against your live API with the submitted demo accounts (no passwords or tokens are shown). They only read data, use a non-existent record id for write attempts, and never change real records. Group-permission rules and ban behaviour are judged from the code scan instead, to avoid changing demo data. An expired token cannot be forged from outside, so expiry is judged from the decoded lifetime.

**Result:** 6 Pass, 3 Fail, 1 Needs attention (10 checks).

**API sign-in:** admin1: signed in through the API; user1: could not sign in (login HTTP 422); user2: could not sign in (login HTTP 422).

*The API docs are not reachable, so the route list was rebuilt from the repository source; routes that exist only at runtime are not covered.*

| Group | Test | Expected | Actual | Result |
|---|---|---|---|---|
| JWT | No token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Invalid token on a protected route | 401 | HTTP 401 | Pass |
| JWT | Access token is a signed JWT | three-part JWT | token is not a JWT (opaque, cookie, or missing) | Needs attention |
| JWT | User lists own sessions | a sessions route | no sessions route in the API docs | 🔴 **Fail** |
| JWT | Refresh endpoint | a refresh route | no refresh route in the API docs | 🔴 **Fail** |
| JWT | Logout endpoint | a logout route | no logout route in the API docs | 🔴 **Fail** |
| RBAC | No token on an admin route | 401 or 403 | HTTP 401 | Pass |
| RBAC | Admin calls the same routes | 2xx | 2 of 2 returned 2xx | Pass |
| Backend | Malformed login request | 4xx JSON error without internals | HTTP 422 | Pass |
| Backend | Unknown route | 404 JSON | HTTP 404 | Pass |
| Browser | Protected page after signing out | login page | still shown for admin1 | Needs attention |
| Browser | Where the access token is kept | memory, or an httpOnly cookie | localStorage (readable by any script on the page) | Note |

**What these results mean**

- **Access token is a signed JWT:** The requirement is a signed JWT containing user id and role.

**Admin dashboard routes found in the live API**

| Feature | Route | Admin | Ordinary user | Notes |
|---|---|---|---|---|
| Overview statistics | `/api/admin/stats` | HTTP 200 | HTTP not run | application/json |

![JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).](screenshots/2230673/rbac_api_report.png)

*JWT and RBAC API test report, rendered from the recorded responses of the live API calls (no account details).*

![Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).](screenshots/2230673/rbac_denied_api.png)

*Browser request to the protected API route `/api/admin/stats` without a token: HTTP 401 (denied).*

### Group Permission Combination Test (Live)

The live group permission test could not run: the API schema was not reachable, so routes could not be discovered. The repository scan above is the only evidence for group permission combinations.

### Hand Test of Roles and Access (Browser, API, Code)

These checks were repeated by hand for this project in three steps: the browser, then the API routes, then the code. The submitted demo accounts were used (new test users only where sign-up worked).

- **Browser:** 1 of 5 submitted accounts signed in (could not sign in: admin2, user1, user2, user3).
- **Pages that mention groups, teams, members, roles or permissions:** none were found in the navigation.
- **API:** not run (fewer than two submitted accounts could sign in through the API).
- **Group permissions:** not testable live (the API schema was not reachable, so routes could not be discovered).
- **Code review:** roles in code: admin, books, customers, customer, orders, low_stock; role-based checks found in 5 place(s).

### Screenshots of Issues and Failures

Each image below shows a failure, a rejected sign-in, a server error or another issue seen during the live tests. The API images are rendered from the recorded requests and responses (tokens, passwords and email addresses removed); the page images are browser screenshots with account details masked.

![Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).](screenshots/2230673/issue_api_1.png)

*Issues and failures from the live tests, rendered from the recorded requests and responses (page 1 of 1; tokens, passwords and email addresses removed).*

![Sign-in with the submitted admin2 credentials was rejected: "A little more reading, a lot more living. Free shipping on orders over $50 bookhaven YOUR NEXT CHAPTER STARTS HERE Home Books Sign in Bag 0 " (account details masked).](screenshots/2230673/issue_login_1.png)

*Sign-in with the submitted admin2 credentials was rejected: "A little more reading, a lot more living. Free shipping on orders over $50 bookhaven YOUR NEXT CHAPTER STARTS HERE Home Books Sign in Bag 0 " (account details masked).*

![Sign-in with the submitted user1 credentials was rejected: "A little more reading, a lot more living. Free shipping on orders over $50 bookhaven YOUR NEXT CHAPTER STARTS HERE Home Books Sign in Bag 0 " (account details masked).](screenshots/2230673/issue_login_2.png)

*Sign-in with the submitted user1 credentials was rejected: "A little more reading, a lot more living. Free shipping on orders over $50 bookhaven YOUR NEXT CHAPTER STARTS HERE Home Books Sign in Bag 0 " (account details masked).*

### Mistakes and Improvement Areas

**Fix first (security and correctness)**

- 🔴 **Logout endpoint:** no logout route in the API docs. 

**Required items that are not available**

- 🔴 **Passwords hashed with argon2 or bcrypt** - not available. Hash passwords with argon2 (argon2-cffi) or bcrypt (passlib) and check them with the library's verify function; never store or compare plain text.
- 🔴 **Server-side pepper from an environment variable** - not available. Read a secret pepper from an environment variable (for example `PEPPER`), apply it before hashing (HMAC the password with it), and keep it out of the repository.
- 🔴 **Short access-token lifetime (15 minutes or less)** - not available. Set the access-token lifetime to 15 minutes or less, and use a refresh token for longer sessions.
- 🔴 **Token contains the user id and role** - not available. Put the user id (`sub`) and the role in the token payload, and still reload the user from the database on each request so role changes and bans apply immediately.
- 🔴 **Token verified on every protected request (401 for missing, invalid, tampered or expired)** - not available. Verify the signature and `exp` in one shared dependency (for example `get_current_user`) used by every protected route, and return 401 for missing, malformed, tampered or expired tokens.
- 🔴 **Logout really invalidates the session** - not available. On logout, revoke the refresh token or session row on the server and clear the cookie, so the session cannot be restored.
- 🔴 **Only the owner can delete, rename or manage members** - not available. Allow delete, rename and member management only when `group.owner_id == current_user.id` (admins excepted).
- 🔴 **Unique salt per password (automatic in bcrypt/argon2, or an explicit random salt)** - not available. Use bcrypt or argon2 (they add a unique random salt automatically), or generate a random salt per user with `os.urandom` and store it next to the hash.
- 🔴 **Group access types: members hold different permission combinations (for example create, edit, delete) enforced on the server** - not available. Give each group member its own permissions (for example `can_create`, `can_edit`, `can_delete` or roles such as viewer, editor and manager), let the owner choose them, and check the permission in every group endpoint so one member can edit but not create or delete.
- 🔴 **Admin cannot change their own role or ban another admin** - not available. In the admin service, refuse role changes on yourself and bans of other admins, with clear 400 or 403 errors.
- 🔴 **Users list with search, filters and pagination** - not available. Add a paginated users list with `search`, `role` and `status` filters.
- 🔴 **Ban and unban with a reason** - not available. Add ban and unban endpoints that store the reason, the admin and the time.
- 🔴 **Role change** - not available. Add an admin-only role change endpoint with the self-change safety rule.

**Partly done or weak**

- 🔴 **Access token is a signed JWT** - Issue a signed JWT (PyJWT or python-jose) with an `exp` claim and a signing key from the environment.
- 🔴 **httpOnly refresh cookie or hashed server-side refresh token** - Store the refresh token in an httpOnly, Secure, SameSite cookie (or as a hashed value in the database), never in localStorage.
- 🔴 **Refresh-token rotation or revocation** - Rotate the refresh token on every use (store its `jti` or hash, mark the old one revoked) and reject a token that is used twice.
- 🔴 **Admin-only access is checked on the server** - Protect every admin route with one server-side check (for example a `require_admin` dependency) so ordinary users get 403.
- 🔴 **Frontend route guards and role-based menus** - Add route guards (`RequireAuth`, `RequireRole`) and build menus from the user's role; the server rules stay the real protection.
- 🔴 **Overview statistics** - Add an admin overview endpoint with counts for users, banned users, records, groups and new users in the last 7 days.
- 🔴 **Consistent error responses, no stack traces to the client** - Register global exception handlers that return one JSON error shape and never include exception text or stack traces.
- 🔴 **No secrets in the repository (only .env.example)** - Remove secrets from the repository, rotate any that were committed, read them from environment variables and commit only `.env.example`.

### Folder and Codebase Structure Review

Scan of the final repository (17 tracked files, 1 backend source files, 2 frontend source files).

**Technology stack check:** the required stack is a Python FastAPI backend and a React with TypeScript frontend. Confirmed: FastAPI is imported in 1 backend files, and the frontend is React with 2 TypeScript (`.ts`/`.tsx`) files and no JavaScript source.

**Issues and how to improve**

| Priority | Area | Issue | Guideline |
|---|---|---|---|
| 🔴 Medium | Backend | No central configuration module (`config.py` / `settings.py`). | Read all environment variables in one `Settings` class (pydantic-settings) and import it everywhere, instead of calling `os.getenv` in many files. |
| 🔴 Medium | Repository | No `.env.example` file. | Commit a `.env.example` listing every variable name (for example `DATABASE_URL`, `JWT_SECRET`, `PEPPER`, `FRONTEND_ORIGIN`) with safe placeholder values. |
| Low | Documentation | The README does not describe: setup/run steps, live URLs. | Add those sections so the instructor (and the next developer) can run and test the project without asking. |
| Low | Documentation | Report parts not found as files in the repository: TDD. | Keep the PRD, SRS and TDD (or a `FINAL_REPORT.md` that contains them) in `docs/` as the sample report shows. |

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
