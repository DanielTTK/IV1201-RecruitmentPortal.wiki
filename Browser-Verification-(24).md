# Browser Verification

This document records manual browser verification for the Recruitment Portal.

Purpose is to show compliance with the project requirement that all published web pages must work well in the browsers specified in the requirements:
- Edge
- Firefox
- Chrome
- Safari

## Scope

This log covers browser checks performed after major PR's merged after 2026-02-18.

## Test process

For each major PR merged to main, a short manual test in the required browsers is performed.

The test verifies that:
- pages render correctly
- links and navigation work
- forms can be filled in and submitted
- validation messages appear
- authenticated flows work
- no browser-specific layout or interaction issues block normal use

## Verification log

### Major PR 1 - Authentication, authorization, and initial applicant flow
**Relevant commits**
- `552601b` Authentication, Authorization, ApplicationService, adding some code lines for the thymeleaf templates
- `414832b` Made changes to security config so exceptions could be handled properly, and login flow

**Pages checked**
- `/home`
- `/loginPage`
- `/loginAdmin`
- `/register`

**What was tested**
- Home page loads
- Login pages load
- Register page loads
- Authentication works
- Role-based routing works
- Basic layout renders correctly

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.58 | macOS (desktop) | André | 2026-02-19 |
| Firefox | 147.0.4 | macOS (desktop) | André | 2026-02-19 |
| Chrome | 145.0.7632.109/110 | macOS (desktop) | André | 2026-02-19 |
| Safari | 26.3 | macOS (desktop) | André | 2026-02-19 |

---

### Major PR 2 — Apply flow and review flow
**Relevant commits**
- `5211260` Updated the securityConfig, updated logic for DTO, implemented competenceReview
- `0003774` Modified securityconfig, updated the competenceProfile controller to include preview of the application, added logic to DTO

**Pages checked**
- `/competenceProfile`
- review page
- `/userPage`

**What was tested**
- Add competence rows
- Add availability rows
- Review step renders correctly
- Application can be submitted
- Submitted application appears on the user page

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.70 | macOS (desktop) | André | 2026-02-20 |
| Firefox | 147.0.4 | macOS (desktop) | André | 2026-02-20 |
| Chrome | 145.0.7632.109/110 | macOS (desktop) | André | 2026-02-20 |
| Safari | 26.3 | macOS (desktop) | André | 2026-02-20 |

---

### Major PR 3 — Validation and user page improvements
**Relevant commits**
- `513d35f` Improved client-side validation, UserPageController + various bug fixes
- `3177b3d` Merge pull request for improved client-side validation / user page fixes

**Pages checked**
- `/register`
- `/loginPage`
- `/competenceProfile`
- `/userPage`

**What was tested**
- Required fields
- Client-side validation behavior
- Error message display
- User page rendering and actions
- No browser-specific issues in the form flow

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.82 | macOS (desktop) | André | 2026-03-02 |
| Firefox | 148.0 | macOS (desktop) | André | 2026-03-02 |
| Chrome | 145.0.7632.116/117 | macOS (desktop) | André | 2026-03-02 |
| Safari | 26.3 | macOS (desktop) | André | 2026-03-02 |

---

### Major PR 4 — Status cleanup, integration validation, logging, documentation cleanup
**Relevant commits**
- `3edfa57` Updated application statuses
- `9504e16` Add integration layer validation (29) + event logging (9)
- `cdd91e3` Complete javadoc

**Pages checked**
- `/register`
- `/loginPage`
- `/userPage`
- `/competenceProfile`

**What was tested**
- Existing user flow still works after status cleanup
- Pages render correctly after backend validation changes
- No browser regressions after cleanup work
- Main flows still work in all tested browsers

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.82 | macOS (desktop) | André | 2026-03-05 |
| Firefox | 148.0 | macOS (desktop) | André | 2026-03-05 |
| Chrome | 146.0.7680.66 | macOS (desktop) | André | 2026-03-05 |
| Safari | 26.3 | macOS (desktop) | André | 2026-03-05 |

---

### Major PR 5 — Recruiter application overview work
**Relevant commits**
- `d8fc870` Start of showing all applications
- `c15f437` Deleted query and added transactional method to retrieve all applications
- `b8d7334` Changed the status to unhandled
- `559510d` Merge pull request from application-overview
- `0ec8527` Removed a status that is no longer needed

**Pages checked**
- recruiter/admin application (overview page)
- `/loginAdmin`

**What was tested**
- Recruiter-facing application overview renders
- Status values render correctly
- Login to recruiter portal still works
- No browser-specific issues in the overview page

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.97 | macOS (desktop) | André | 2026-03-07 |
| Firefox | 148.0 | macOS (desktop) | André | 2026-03-07 |
| Chrome | 146.0.7680.66 | macOS (desktop) | André | 2026-03-07 |
| Safari | 26.3 | macOS (desktop) | André | 2026-03-07 |

---

### Major PR 6 — Login-related tests and login stability fixes
**Relevant commits**
- `7566499` Added and finalized LoginForm tests and Login flow tests
- `c82d483` Merge pull request from LoginFrontendAndBackendTestsSpringBootTestFix

**Pages checked**
- `/loginPage`
- `/loginAdmin`
- authenticated redirect targets

**What was tested**
- Login page rendering
- Failed login feedback
- Successful login flow
- Recruiter/applicant routing still works
- No browser-specific issues in login forms

**Result**
| Browser | Version | OS / Device | Tested by | Date |
|---|---|---|---|---|
| Edge | 145.0.3800.97 | macOS (desktop) | André | 2026-03-07 |
| Firefox | 148.0 | macOS (desktop) | André | 2026-03-07 |
| Chrome | 146.0.7680.66 | macOS (desktop) | André | 2026-03-07 |
| Safari | 26.3 | macOS (desktop) | André | 2026-03-07 |

---

## Final summary

No issues related to browsers that break the required functionality have been identified.

This document is maintained as part of the handover documentation and evidence for the browser compatibility requirement (24).