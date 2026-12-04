# CSE309 Final Project Assessment Rubric

The entire final project is **40 marks**: **implementation 30** plus the **code defense viva 10**.
Your feedback report shows your total marks out of 40 only; no breakdown is given.
The report, the demo video and any late-submission rules are announced separately on Google Classroom.

## Marks overview

| Part | Maximum |
| --- | ---: |
| Implementation: live testing 10, authentication and JWT 5, RBAC and group permissions 5, security and admin 5, code quality and organization 5 | 30 |
| Code defense viva | 10 |
| **Total final project** | **40** |

## Implementation: 30 marks

| Area | Maximum |
| --- | ---: |
| Live testing on the deployed URLs | 10 |
| Authentication and JWT | 5 |
| RBAC and group permissions | 5 |
| Security and admin | 5 |
| Code quality and organization | 5 |

### Live testing: 10

| Criterion | Maximum |
| --- | ---: |
| Submitted frontend loads and main navigation, reloads and responsive layout are usable | 2 |
| Deployed API is reachable, its documented routes respond, and the frontend communicates with it | 2 |
| Submitted accounts can log in and reach the appropriate user and admin views | 2 |
| The main application workflow, including an appropriate group or admin workflow, works end to end | 2 |
| Data persists across reloads or sessions | 1 |
| Loading, error and empty states are usable during the tested workflows | 1 |

### Authentication and JWT: 5

| Criterion | Maximum |
| --- | ---: |
| Salt and pepper strategy: passwords use a slow hash with a unique salt and a server-side pepper | 1.25 |
| Access tokens: signed JWT with appropriate claims and a short expiry, verified on protected requests; invalid or tampered tokens are rejected | 1.25 |
| Refresh tokens: issued and stored safely and used to obtain new access tokens | 1.25 |
| Refresh token invocation: rotation or revocation, reuse of an old token is rejected, and logout ends the session | 1.25 |

### RBAC and group permissions: 5

Any RBAC design is accepted. What matters is that roles and group access types are enforced on the server and can be shown with different users.

| Criterion | Maximum |
| --- | ---: |
| Admin role: admin users have privileged access and ordinary users are denied admin endpoints and pages | 2 |
| Group access types: members of a group can hold different permission combinations (for example create, edit and delete; edit only without create or delete) and the server enforces each combination | 2 |
| Only authorized owners manage groups and members; nonmembers are denied where appropriate | 1 |

### Security and admin: 5

| Criterion | Maximum |
| --- | ---: |
| Admin dashboard presents useful overview and filtered user/content information | 1.25 |
| Admin actions enforce safeguards, including ban and role-change protections | 1.25 |
| Input validation and safe errors are implemented | 1.25 |
| Secrets are handled appropriately (no hard-coded or fallback keys) | 1.25 |

### Code quality and organization: 5

| Criterion | Maximum |
| --- | ---: |
| Frontend and backend responsibilities are separated | 1 |
| Backend routes, services, models and security logic are organized coherently | 1 |
| Frontend components, pages and API handling are organized coherently | 1 |
| Naming, structure and error handling make the implementation maintainable | 1 |
| Project setup and run instructions are clear and reproducible | 1 |

### How the implementation is scored

- Each criterion is scored from its own evidence, with partial credit in 0.25-mark steps. No criterion exceeds its maximum.
- Live-testing points need evidence from the deployed application; code alone does not prove that a deployed workflow works.
- An unavailable or untested check is not treated as proof that a feature is missing.
- Instructor-approved penalties are applied once, separately from the earned marks.
- The viva mark (out of 10) is added to the implementation mark (out of 30) to give the final project mark out of 40.

## Code defense viva: 10 marks

Individual viva, 4 to 7 minutes, in class. The instructor picks random parts of your code. Marks reflect how well you can:

- Explain the JWT flow in your code: salt and pepper, how access and refresh tokens are created, verified, refreshed and revoked, and what happens when they expire.
- Explain how your RBAC works and how endpoints use it (request, role or permission check, response), including the admin role and group permission combinations.
- Explain any randomly selected part of your code: what it does, why it is written that way, what happens if a line is changed or removed, and what could go wrong.
- Answer questions about your design choices and security risks.

If a part of the code cannot be explained, the credit for that part may be reduced.

Grace marks are added where the viva mark would otherwise be below 4; the feedback report then shows both the original and the grace viva marks.
