# Sprint 2 - MVP 

## Contents

1. Goal and deliverables.
2. MVP V2 development.
3. Updates to previous documents.
4. Backlog and Sprint closure.
5. Ceremonies and evidence.
6. Second version of the business case.
7. Test cases designed and executed.
8. Automated software testing.
9. Usability testing protocol.
10. Presentation and defense.
11. Final delivery checklist.
12. Appendix: Bug #59 regression scenarios.

---

## 1. Goal and Deliverables

**Proposed goal for team consolidation:** improve Hotel Lindomar's reservation management, permissions, and staff operations, with rules verified through automated tests and a usability protocol prepared for Sprint 3.

Approval of the goal and official Sprint dates must be supported by Sprint Planning evidence.

The master document requires deliverables to be recorded in the Wiki or project management tool. A downloadable file does not replace publication there.

| Master Document Deliverable | Location on This Page | Evidence Status |
|---|---|---|
| Software product committed for Sprint 2 | Section 2 | Integrated code; evidence of client acceptance pending |
| Updates to previous documents, when necessary | Section 3 | Changes identified; editorial review pending |
| Updated backlog and Sprint closure | Section 4 | Issue status reviewed; two tasks remain open |
| Ceremony evidence | Section 5 | Weekly page available; specific minutes or recording references missing |
| Second version of the business case | Section 6 | Qualitative draft for team and client validation |
| Test cases designed and executed | Section 7 | Execution results available; functional traceability organized |
| Automated software tests | Section 8 | Suites executed; coverage and separation of some scenarios pending |
| Usability protocol | Section 9 | Planning proposal; execution planned for Sprint 3 |
| Client and instructor presentation | Section 10 | Proposed script; dates, attendance, and recordings pending |

**Master document weights:**

| Deliverable | Weight |
|---|---:|
| Automated software testing | 30% |
| Usability testing protocol | 20% |
| MVP V2 development | 30% |
| Presentation | 20% |

The master document is used as the reference. The Week 11 slides show a different distribution that should be clarified with the instructor before calculating grades.

---

## 2. MVP V2 Development

### 2.1. Sprint Functionality

| Story | Functionality Observed in Code | Issue Status at Review | Evidence |
|---|---|---|---|
| HU-06 | Room details before booking: features, amenities, configurable photo, availability, and date-based total | Closed | [#6](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/6) |
| HU-11 | Policy-based cancellation, history, date release, and refund entry | Closed | [#11](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/11) |
| HU-24 | Role assignment, permission checks, and session revocation after an actual role change | Closed | [#24](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/24) |
| HU-25 | Task assignment to employees with input validation | Closed | [#25](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/25) |
| HU-26 | Employee access to their own assigned tasks | Closed | [#26](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/26) |
| HU-27 | Starting pending tasks and protecting status transitions | Closed | [#27](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/27) |
| HU-28 | Completing own in-progress tasks, completion timestamp, and optional photo | Closed | [#28](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/28) |
| HU-34 | Room-status indicators and occupancy percentage, including empty inventory | Closed | [#34](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/34) |
| Bug #59 | Rejecting removal from service when a room has active reservations | Closed | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |

The implementation also retains automatic room preparation tasks on booking and housekeeping tasks when a room becomes vacant.

These are documented code behaviors; they are not added as newly committed stories without backlog validation.

### 2.2. Relevant Business Rules

- The current policy allows cancellation before 13:00 on the arrival date: two hours before the 15:00 check-in, in `America/Bogota`. This is a prototype rule; client approval must be documented.
- A refund is an internal financial entry for the reservation's original amount. No payment gateway transaction is evidenced.
- An actual role change revokes previous sessions. Administrators cannot change their own role.
- A `CONFIRMED` or `CHECKED_IN` reservation with check-out later than today prevents a change to `MAINTENANCE` or `OUT_OF_SERVICE`, through PATCH and PUT, returning HTTP 409.
- A task follows `PENDING → IN_PROGRESS → DONE`. Ownership and role are checked on the server.

### 2.3. Integration and Execution

The integration is available in [main, evaluated version](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/f88be968e19c117b477337edee507d394b94fc8f).

Development contributions were integrated through:

- [PR #74](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/74).
- [PR #75](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/75).

From the repository root, with Docker available:

    docker compose up --build -d --wait
    docker compose ps

Default access:

- Frontend: `http://localhost:3000`.
- API: `http://localhost:8080`.

See the repository README for prerequisites and demo accounts.

These commands are reproduction instructions, not a claim that a new Docker execution was performed for this page.

### 2.4. Versioned MVP Visual Evidence

The following screenshots already exist in the evaluated repository. They are previous visual evidence of development contributions, not a newly performed test session.

#### MVP-E01 - HU-06: Room Details

The image shows the unavailable-photo message when no picture is configured.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu06-detalle.png" alt="MVP-E01 - HU-06 - Room details" width="900"></p>

#### MVP-E02 - HU-11: Cancelled Reservation Retained in History

This screenshot demonstrates the visible status. Backend assertions verify the financial entry.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu11-cancelada.png" alt="MVP-E02 - HU-11 - Cancelled reservation" width="900"></p>

#### MVP-E03 - HU-24: Roles and Permissions

Server authorization is verified through tests. An interface screenshot alone does not prove access control.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu24-roles.png" alt="MVP-E03 - HU-24 - Roles and permissions" width="900"></p>

---

## 3. Updates to Previous Documents

| Document | Required Update | Completion Criterion |
|---|---|---|
| Sprint 0: scope and limitations | Update old limitations regarding passwords, authorization, and reservations with reference to the current version | Preserve historical context and distinguish progress by version |
| Sprint 1: CP-19 | Retain its failed result and link the Sprint 2 rerun | Do not overwrite the historical finding with a new result |
| HU-06 documentation | Remove the incorrect association between #59 and photographs | #59 concerns HU-18/CA-02/CP-19; the editorial correction is prepared locally |
| Wiki automated testing strategy | Correct claims about JaCoCo, performance, and merge blocking | Include only verifiable configuration and results |
| Business case V1 | Reference it as the baseline for V2 | Do not present historical market figures as updated data without verifying sources |

---

## 4. Backlog and Sprint Closure

| Technical Item | GitHub Status at Review | Verified Situation / Pending Action |
|---|---|---|
| TT-03 / #70 | Open | CI for PRs to main exists; JaCoCo is missing from pom.xml and verifiable required-check evidence is unavailable |
| TT-04 / #71 | Closed | The recorded local run passed Checkstyle, Spotless, ESLint, and Prettier |
| TT-05 / #72 | Open | Full redesign, mobile adaptation, and accessibility require their specific acceptance; screenshots alone do not close this task |
| Eight Sprint stories and #59 | Closed | A closed issue does not replace testing or client acceptance |
| Additional 64-scenario QA suite | Prepared locally | Integration and publication pending; it is not yet part of the remote base commit |

At review, 12 issues were labeled Sprint 2:

- **10 closed.**
- **2 open.**

Project board state, iteration, and formal closure must be checked separately. They cannot be inferred solely from issue status.

### Pending Closure Actions

1. Resolve or replan #70 and #72 with justification.
2. Integrate local tests intended for delivery.
3. Update the project board.
4. Record client acceptance.
5. Confirm formal Sprint closure.

The Sprint must not be presented as fully closed while this evidence remains missing.

---

## 5. Ceremonies and Evidence

The [Weekly page](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Weekly) contains progress reports.

Statements of completed work do not replace recordings, minutes, or technical evidence supporting each claim.

| Ceremony | Required Record | Evidence at Review |
|---|---|---|
| Sprint Planning | Date, attendees, approved goal, committed scope, and capacity | **Pending:** link specific minutes or recording |
| Follow-up / Weekly | Progress, blockers, decisions, and owners | Weekly page available; complete evidence associated with each relevant meeting |
| Client Review | Demo, accepted features, feedback, and pending items | **Pending:** minutes, recording, and verifiable acceptance |
| Retrospective | What worked, what to improve, and actions with owners and dates | **Pending:** actual minutes and commitments |

### Required Record for Each Ceremony

| Field | Information to Record |
|---|---|
| Ceremony | Actual meeting name |
| Date | Actual meeting date |
| Attendees | People who attended |
| Evidence | Accessible recording, minutes, or photo link |
| Decisions | Agreements reached |
| Actions | Follow-up activities |
| Owner | Person responsible for each action |
| Follow-up date | Agreed deadline |

Dates, attendees, decisions, and evidence links must be completed using actual records.

---

## 6. Second Version of the Business Case

**Status:** qualitative update draft based on the observed product.

Team and client review are required before presenting this version as approved.

The baseline is the [Sprint 1 business case](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Sprint-1).

### 6.1. Problem and Beneficiaries

Lindomar aims to centralize reservations, availability, and internal tasks previously coordinated through separate tools.

Guests, administrators, and employees remain the main users:

- **Guests:** review rooms, make reservations, and manage their reservations.
- **Administrators:** manage operational information, permissions, assignments, and occupancy.
- **Employees:** identify their assigned work and report progress and completion.

The independent hotel segment of 20 to 40 rooms is retained as a project assumption, not as market sizing demonstrated in this review.

### 6.2. Value Proposition Evolution

| MVP V2 Improvement | Need Addressed | Expected Benefit, Not Yet Measured with Real Users |
|---|---|---|
| Room details and date-based availability | Making an informed booking decision | Less uncertainty about room selection |
| Cancellation with history and rules | Managing changes of plans | Clearer reservation management and traceability |
| Roles and session revocation | Defining responsibilities | Reduced exposure to unauthorized operations |
| Assigned tasks and progress states | Coordinating daily operations | Better tracking of responsibilities |
| Occupancy by room status | Understanding inventory | Better support for operational decisions |
| Bug #59 protection | Avoiding a confirmed reservation in a room removed from service | Greater consistency between reservations and operations |

### 6.3. Feasibility, Risks, and Pending Validation

The current solution uses:

- A web application.
- A Spring Boot API.
- PostgreSQL for deployment.
- H2 for local automated tests.

The code demonstrates prototype functionality but does not establish operational savings, financial return, actual adoption, or market validation.

| Aspect | Information Required to Validate V2 |
|---|---|
| Costs | Development, infrastructure, maintenance, training, and support, with sources and time period |
| Benefits | Baseline times/errors and subsequent measurement; improvement percentages require actual data |
| Commercial model | Confirm whether this is an internal solution, a licensed product, or a service and how it will be funded |
| Client validation | Record actual Review feedback and decisions |
| Risks | Adoption, data integrity, production operation, backups, and access control |
| Decision | Document continuation, adjustments, or scope changes after evidence validation |

No unsupported revenue, commercial prices, ROI, or new statistics are included.

This section is not an approved financial study.

---

## 7. Test Cases Designed and Executed

**Recorded execution:** October 14, 2026, using the stated base version plus the local #59 extension.

The following `CP-S2-W-*` codes organize this page. They are not new acceptance criteria and do not replace team cases.

Where an issue lacks numbered criteria, traceability is retained through the story and executed method.

| Case | Story / Rule | Steps and Expected Result | Result / Executable Evidence |
|---|---|---|---|
| CP-S2-W-01 | HU-06, details | Query a room with valid dates; obtain features, nights, total, and availability | **Passed:** roomDetailsContainCurrentInformationAndPeriodPrice |
| CP-S2-W-02 | HU-06, alternative | Query invalid dates or a missing room; reject with 400/404 | **Passed:** missingRoomAndInvalidDatesHaveExplicitErrors |
| CP-S2-W-03 | HU-11, cancellation | Cancel within the deadline; preserve history, release dates, and record one original-amount refund | **Passed:** cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce |
| CP-S2-W-04 | HU-11, alternative | Attempt to cancel a started/completed stay; reject without refund | **Passed:** startedAndCompletedStaysCannotBeCancelledEvenByAdmin |
| CP-S2-W-05 | HU-24, roles | Change a role as administrator and verify previous session revocation | **Passed:** adminCanAssignRolesAndAllOldSessionsAreRevoked |
| CP-S2-W-06 | HU-24, alternative | Attempt self-role change and invalid roles; reject according to the rule | **Passed:** roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers |
| CP-S2-W-07 | HU-25 | Assign a valid task to an employee; persist as PENDING | **Passed:** adminAssignsOnlyValidTasksToEmployees |
| CP-S2-W-08 | HU-25, alternative | Assign to invalid role/employee or submit invalid data; reject | **Passed:** taskAssignmentRejectsWrongRoleUnknownEmployeeAndInvalidFields |
| CP-S2-W-09 | HU-26 | Query own tasks; include own, exclude others, and deny guest access | **Passed:** employeeViewsOnlyOwnAssignedTasks; scenarios within one method |
| CP-S2-W-10 | HU-27 | Start own task; prevent skipped/reversed transitions and changes to another employee's task | **Passed:** employeeCanStartOwnPendingTaskButCannotSkipOrReverseTheWorkflow; scenarios within one method |
| CP-S2-W-11 | HU-28 | Complete own in-progress task; prevent completing pending/other tasks or completing twice | **Passed:** employeeCompletesOnlyAnOwnInProgressTaskAndCannotCompleteItTwice; scenarios within one method |
| CP-S2-W-12 | HU-34 | Query five room states and calculated occupancy | **Passed:** dashboardReportsEveryRoomStateAndTheOccupancyRate |
| CP-S2-W-13 | HU-34, alternative | Query dashboard with no rooms; return zero occupancy | **Passed:** dashboardUsesZeroOccupancyWhenThereAreNoRooms |
| CP-19 | HU-18/CA-02/#59 | Attempt removal from service with an active reservation, then query the reservation | **Passed locally:** see QA-E01 to QA-E03 |

Details, cancellation, and role methods are in `Sprint2IntegrationTest`.

Task and dashboard methods are in `StaffSprint2IntegrationTest`.

Complete steps and assertions remain in the test source. This table summarizes automated results, not new independent manual executions.

### 7.1. Bug #59 Background

During Sprint 1, CP-19 identified an inconsistency: an administrator could mark a room as unavailable while the guest's reservation remained confirmed.

The original failed result is preserved in Sprint 1.

The evaluated base version already contained the fix. This review verified that fix and added 64 local regression scenarios.

**HU-18 / CA-02:** given a room with an active reservation, an attempt to make the room unavailable must prevent an inconsistent state or clearly handle the affected reservation.

The implemented alternative is to reject the conflicting room change.

### 7.2. Current CP-19 Evidence

#### QA-E01 - Maintenance Attempt Rejected

**Preconditions:** room QA59 is available and has a confirmed reservation for October 20–22, 2026.

**Action:** the administrator attempts to change the room to Maintenance.

**Actual result:** HTTP 409; QA59 remains Available.

<p align="center"><img src="https://github.com/user-attachments/assets/f509f9d2-688e-4072-9dab-964eb62aeb7f" alt="QA-E01 - CP-19 - Maintenance rejected" width="900"></p>

#### QA-E02 - Out of Service Attempt Rejected

**Action:** the administrator attempts to change the same room to Out of Service.

**Actual result:** HTTP 409; the previous status is preserved.

The same visible final status in both screenshots represents two different rejected attempts.

<p align="center"><img src="https://github.com/user-attachments/assets/21618172-f9a2-4fef-9bc3-9b1c6cb2725c" alt="QA-E02 - CP-19 - Out of Service rejected" width="900"></p>

#### QA-E03 - Guest Reservation Preserved

**Action:** after both rejected attempts, the guest opens My Reservations.

**Actual result:** the reservation remains confirmed and consistent with a room that was not removed from service.

Local test data: QA59, October 20–22, 2026.

<p align="center"><img src="https://github.com/user-attachments/assets/4b0d7c17-939a-46f5-9bdb-d854e6e5008e" alt="QA-E03 - CP-19 - Guest reservation preserved" width="900"></p>

The actual Spanish interface message was:

> La habitación tiene reservas activas. Reubica o cancela las reservas antes de retirarla del servicio.

English translation:

> The room has active reservations. Relocate or cancel the reservations before removing it from service.

### 7.3. CP-19 Execution Summary

| Verification | HTTP Response | Final Room Status | Final Reservation Status | Result |
|---|---|---|---|---|
| Attempt MAINTENANCE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| Attempt OUT_OF_SERVICE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| View My Reservations | Successful query | AVAILABLE, verified through API | CONFIRMED | **Passed** |

Test data was prepared through the API in an isolated local database. The interface workflow was executed using Playwright.

The reservation correctly remains confirmed because the conflicting change to the room was rejected.

---

## 8. Automated Software Testing

### 8.1. Strategy: Master Document Table

| Functionality | Test Type | Justification |
|---|---|---|
| HU-06: details and availability | Parameterized integration | Checks API, room data, calculations, and operational states |
| HU-11: cancellation and deadline | Integration and unit | Checks persistence/refund and temporal boundaries using a fixed clock |
| HU-24: roles and sessions | Integration | Checks actual server permissions and session revocation |
| HU-25 to HU-28: task workflow | Integration | Checks assignment, ownership, and transitions over persisted data |
| HU-34: occupancy | Integration | Compares states and calculation, including empty inventory |
| HU-18 / #59 | Integration, parameterization, and concurrency | Checks both endpoints, statuses, periods, isolation, and simultaneous conflicts |
| CP-19 interface workflow | Playwright E2E | Checks the visible message and subsequent guest query |

Observed authorization uses server validations, including `requireUser` calls.

It is not attributed to `@PreAuthorize` without code evidence.

No performance tests or sub-500 ms latency are presented as executed.

### 8.2. Happy Path and Alternative Flow per Functionality

HU-06, HU-11, HU-24, HU-25, and HU-34 have separate methods covering successful and alternative flows.

HU-26, HU-27, and HU-28 check both scenario types within a single method per functionality.

To strictly demonstrate the master document's minimum of **two automated tests per functionality**, these scenarios still need to be separated into independent tests, executed, and documented.

The total number of assertions or invocations does not replace this per-functionality requirement.

### 8.3. Recorded Local Results

| Suite | Invocations | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| Sprint1IntegrationTest | 37 | 0 | 0 | 0 |
| Sprint2IntegrationTest | 33 | 0 | 0 | 0 |
| StaffSprint2IntegrationTest | 7 | 0 | 0 | 0 |
| CancellationPolicyTest | 4 | 0 | 0 | 0 |
| HotelStoriesIntegrationTest | 2 | 0 | 0 | 0 |
| Bug59RegressionTest, local extension | 64 | 0 | 0 | 0 |
| **Executed local total** | **147** | **0** | **0** | **0** |

The 147 invocations include:

- **83 invocations** from suites in the remote base.
- **64 newly prepared local scenarios** for Bug #59.

They are not 147 manual tests or a CI run with the extension already integrated.

The local extension is not yet part of the remote base commit.

### 8.4. Bug #59 Regression Coverage

| Group | Scenarios | Result |
|---|---:|---|
| Active reservations: two endpoints, two targets, two reservation statuses, and three periods | 24 | **24 passed** |
| Non-conflicting conditions: two endpoints, two targets, and seven conditions | 28 | **28 passed** |
| Active reservation belonging to another room | 4 | **4 passed** |
| One active reservation among inactive reservations | 4 | **4 passed** |
| Concurrent reservation creation and room status change | 4 | **4 passed** |
| **Total** | **64** | **64 passed** |

The seven non-conflicting conditions are:

1. No reservation.
2. Cancelled future reservation.
3. Completed future reservation.
4. Confirmed past reservation.
5. Confirmed reservation with check-out today.
6. Checked-in reservation with past dates.
7. Checked-in reservation with check-out today.

The tests use a fixed June 10, 2030 clock. This synthetic date is not the actual execution date.

Check-out on the current date does not block the change under the implemented rule, which compares `check-out > today`.

### 8.5. Execution Evidence and Limits

Surefire XML files, Maven logs, and frontend logs were retained in the evidence package.

| Evidence | Content |
|---|---|
| QA-E01 | Rejected Maintenance attempt |
| QA-E02 | Rejected Out of Service attempt |
| QA-E03 | Guest reservation after both rejected attempts |
| CP19-navegador.json | HTTP responses and final room/reservation statuses |
| TEST-co.lindomar.Bug59RegressionTest.xml | Results of the 64 new scenarios |
| Other TEST-*.xml files | Results of the 83 existing test invocations |
| backend-verify.log | Maven execution, tests, Spotless, and Checkstyle |
| frontend-lint.log | ESLint and Prettier checks |
| frontend-build.log | Frontend build |

Recorded local checks passed:

- `mvn verify`.
- Spotless.
- Checkstyle.
- `npm run lint`.
- `npm run build`.

H2 in PostgreSQL mode is not an actual PostgreSQL execution.

No coverage percentage was measured. The four concurrent scenarios are not a stress test.

### 8.6. CI, Quality Checks, and Extras

The [versioned workflow](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/.github/workflows/ci.yml) runs backend, frontend, and Docker image builds on PRs to `main`.

In the [reviewed PR execution](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/38580167558), all three jobs succeeded.

This result alone does not establish code coverage or branch protection.

| Extra / Check | Verified Status |
|---|---|
| Static analysis | Configured; recorded local execution passed |
| PR tests | Configured for PRs targeting main |
| Prevent merging when tests fail | **Verification pending:** the protection query did not return verifiable configuration; also review rulesets and permissions |
| JaCoCo | **Pending:** an artifact upload step exists, but pom.xml does not configure the plugin and the workflow ignores a missing report |
| Coverage | **Not measured in this execution:** no verified percentage or threshold available |

### 8.7. Reproduction Commands

From `backend`, with Java 21 and Maven:

    mvn --batch-mode --no-transfer-progress verify

To execute the local Bug #59 suite after adding `Bug59RegressionTest.java` to `backend/src/test/java/co/lindomar/`:

    mvn --batch-mode --no-transfer-progress -Dtest=Bug59RegressionTest test

From `frontend`:

    npm ci
    npm run lint
    npm run build

---

## 9. Usability Testing Protocol

**Status: planning proposal for team validation.**

Only planning is required in Sprint 2. Execution is planned for Sprint 3.

No recruited participants or usability results are evidenced in this review.

### 9.1. Objective

Evaluate whether guests, employees, and administrators:

- Understand navigation.
- Complete their main tasks.
- Interpret reservation, room, and task statuses.
- Understand validation and conflict messages.

### 9.2. Format and Participants

**Proposed format:** moderated in-person or remote sessions, using the same application version and equivalent test data.

**Proposed sample:**

| Profile | Proposed Participants |
|---|---:|
| Guests | 5 |
| Employees | 5 |
| Administrators | 5 |
| **Total** | **15** |

Participants should have experience representative of their role.

This is an exploratory sample, not a statistically representative one.

**To be confirmed:**

- Recruitment.
- Session dates.
- Moderator.
- Observer.
- Location or remote meeting platform.
- Recording arrangements.

**Proposed duration:** 20 to 30 minutes per session.

### 9.3. Hypotheses, Tasks, Questions, and Measurable Criteria

The following thresholds are proposed targets, not results or approved requirements.

Hypotheses are based on the interface and risks in the observed workflow.

| ID / Profile | Hypothesis | Participant Task | Research Question | Proposed Criterion |
|---|---|---|---|---|
| U01 / guest | Details before booking help users decide and complete a reservation | Find a room for the given dates and needs, review what it offers, and book it | Are features, availability, and total understood before confirmation? | At least 90% unassisted success; task time up to 3 minutes |
| U02 / guest | A visible policy helps users understand whether cancellation is allowed | Your plans changed: review your next reservation and determine whether you can cancel it; do so if permitted | Are the deadline and final status understood? | At least 4 of 5 complete correctly and explain the result; up to 2 minutes |
| U03 / employee | An own-task list makes work easier to find and update | Find the activity you must perform, report that you started it, and record its completion | Are pending, in-progress, and completed states distinguished? | At least 4 of 5 complete the sequence without help; locate the task within 3 navigation clicks, excluding login |
| U04 / administrator | The task form supports assigning responsibilities without confusion | Assign an inspection to an employee for a specified date | Are the assignee, deadline, and assignment outcome understood? | At least 4 of 5 save a task with correct data; up to 3 minutes |
| U05 / administrator | Indicators distinguish occupancy from operational blocks | Describe how many rooms are occupied and which cannot be offered | Are occupied, reserved, and out-of-service states distinguished? | At least 4 of 5 interpret statuses correctly; up to 1 minute |
| U06 / administrator | The #59 message explains a block without prompting an incorrect action | You need to remove a room from service, but it has an active reservation: attempt the change and explain what happened | Is the reason for rejection and what needs reviewing understood? | At least 4 of 5 explain the conflict; no inconsistent change |

With five guests, reaching at least 90% on U01 requires **five successes out of five**.

Four out of five must not be rounded to 90%.

Tasks within a profile will be counterbalanced where feasible to reduce learning effects.

### 9.4. Session Script

1. Explain the purpose: the system is being evaluated, not the person.
2. Obtain informed authorization to participate and separate permission to record.
3. Use synthetic accounts and data.
4. Ask about prior experience with reservations or the role's tasks.
5. Read each scenario without naming buttons or guiding the solution.
6. Start timing.
7. Record actions, errors, and doubts.
8. Note any help and classify the outcome as assisted.
9. After each task, ask:
   - “What did you expect to happen?”
   - “What made you uncertain?”
   - “How would you interpret this result?”
10. Collect perceived ease on a 1-to-5 scale and one improvement suggestion.
11. Close, thank the participant, and record observations without unnecessary personal data.

The 1-to-5 ease scale is not presented as the System Usability Scale (SUS).

### 9.5. Metrics

**Unassisted success rate:**

    Correctly completed tasks without assistance / valid attempts × 100

Also record:

- Time per task.
- Defined navigation clicks.
- Errors.
- Assistance.
- Status comprehension.
- Perceived ease.

Classify each attempt as:

- Not completed.
- Completed with help.
- Completed without help.

Failures must not be excluded to artificially improve the success rate.

### 9.6. Data Collection Template

| Anonymous Participant | Profile | Task | Outcome | Time | Clicks | Errors / Assistance | Comprehension | Ease 1–5 | Observations |
|---|---|---|---|---|---|---|---|---|---|
| Execution pending | — | — | Not executed | — | — | — | — | — | Complete in Sprint 3 |

### 9.7. Planned Analysis

1. Analyze results by profile and task.
2. Compare results against the proposed criteria.
3. Classify hypotheses as supported, unsupported, or inconclusive.
4. Prioritize findings by impact and frequency.
5. Propose changes linked to the observed findings.
6. Record limitations of the sample and session conditions.

Feature availability alone does not demonstrate usability.

---

## 10. Presentation and Defense

### 10.1. For the Client

Proposed presentation sequence:

1. Approved Sprint goal.
2. Operational problem addressed.
3. Guest workflow demonstration.
4. Employee workflow demonstration.
5. Administrator workflow demonstration.
6. Progress and expected benefits.
7. Outstanding work and limitations.
8. Client feedback and acceptance decisions.

Disclose #70, #72, and pending validations.

Acceptance must be supported by an actual record.

### 10.2. For the Instructor

| Required Area | Presentation Content |
|---|---|
| Development | Demo of the eight stories and corrected #59 behavior |
| Business case | Changes from V1, proposed benefits, assumptions, and pending validation |
| Usability | Tasks, hypotheses, questions, metrics, and Sprint 3 execution plan |
| Automated testing | Run the suite, show happy/alternative cases, results, and limits; distinguish main from the local extension |

### 10.3. Presentation Evidence to Complete

| Item | Status |
|---|---|
| Presentation date | Pending |
| Actual attendees | Pending |
| Slide deck link | Pending |
| Recording | Pending |
| Client/instructor questions | Pending |
| Agreements and follow-up actions | Pending |

Attendance at the defense is mandatory under the master document.

---

## 11. Final Delivery Checklist

- [x] Wiki structure aligned with master document deliverables.
- [x] Verified code, issues, configuration, and results distinguished from proposals.
- [x] Visual evidence linked and historical CP-19 finding preserved.
- [ ] Confirm goal, dates, and commitment through Planning minutes.
- [ ] Review and approve the business case update using actual information.
- [ ] Attach specific ceremony and presentation evidence.
- [ ] Separate happy/alternative tests for HU-26, HU-27, and HU-28 and execute them.
- [ ] Integrate the local QA extension if it will be delivered as Sprint code.
- [ ] Complete or replan TT-03 and TT-05.
- [ ] Verify coverage and required checks.
- [ ] Publish technical evidence files with links accessible to the evaluator.
- [ ] Confirm updated board, client acceptance, and formal Sprint closure.

---

## 12. Appendix: Bug #59 Regression Scenarios

The following scenarios belong to the local `Bug59RegressionTest` extension.

### Conventions

- **M:** MAINTENANCE.
- **FS:** OUT_OF_SERVICE.
- **d±n:** days relative to June 10, 2030.
- **409:** conflicting room status change rejected.
- **200:** room status change accepted and persisted.
- **200/409:** exactly one concurrent operation succeeds and the other is rejected.

For the 24 active-reservation cases, tests verify:

1. HTTP 409.
2. Unchanged persisted room data.
3. Unchanged reservation status.
4. Reservation visibility for its guest.

For accepted changes, tests verify HTTP 200 and the persisted target status.

Concurrent cases verify that booking and an incompatible operational status change cannot both succeed.

<details>
<summary>View the 64 executed scenarios</summary>

| Case | Method | Target | Reservation Status and Period / Condition | Expected and Verified HTTP | Result |
|---|---|---|---|---|---|
| CP-S2-59-001 | PATCH | M | CONFIRMED; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-002 | PATCH | M | CONFIRMED; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-003 | PATCH | M | CONFIRMED; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-004 | PATCH | M | CHECKED_IN; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-005 | PATCH | M | CHECKED_IN; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-006 | PATCH | M | CHECKED_IN; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-007 | PATCH | FS | CONFIRMED; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-008 | PATCH | FS | CONFIRMED; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-009 | PATCH | FS | CONFIRMED; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-010 | PATCH | FS | CHECKED_IN; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-011 | PATCH | FS | CHECKED_IN; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-012 | PATCH | FS | CHECKED_IN; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-013 | PUT | M | CONFIRMED; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-014 | PUT | M | CONFIRMED; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-015 | PUT | M | CONFIRMED; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-016 | PUT | M | CHECKED_IN; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-017 | PUT | M | CHECKED_IN; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-018 | PUT | M | CHECKED_IN; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-019 | PUT | FS | CONFIRMED; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-020 | PUT | FS | CONFIRMED; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-021 | PUT | FS | CONFIRMED; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-022 | PUT | FS | CHECKED_IN; d+5 to d+7 | 409 | **Passed** |
| CP-S2-59-023 | PUT | FS | CHECKED_IN; d-1 to d+1 | 409 | **Passed** |
| CP-S2-59-024 | PUT | FS | CHECKED_IN; d+0 to d+2 | 409 | **Passed** |
| CP-S2-59-025 | PATCH | M | No reservation | 200 | **Passed** |
| CP-S2-59-026 | PATCH | M | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-027 | PATCH | M | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-028 | PATCH | M | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-029 | PATCH | M | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-030 | PATCH | M | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-031 | PATCH | M | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-032 | PATCH | FS | No reservation | 200 | **Passed** |
| CP-S2-59-033 | PATCH | FS | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-034 | PATCH | FS | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-035 | PATCH | FS | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-036 | PATCH | FS | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-037 | PATCH | FS | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-038 | PATCH | FS | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-039 | PUT | M | No reservation | 200 | **Passed** |
| CP-S2-59-040 | PUT | M | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-041 | PUT | M | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-042 | PUT | M | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-043 | PUT | M | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-044 | PUT | M | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-045 | PUT | M | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-046 | PUT | FS | No reservation | 200 | **Passed** |
| CP-S2-59-047 | PUT | FS | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-048 | PUT | FS | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-049 | PUT | FS | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-050 | PUT | FS | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-051 | PUT | FS | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-052 | PUT | FS | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-053 | PATCH | M | CONFIRMED reservation for another room; future | 200 | **Passed** |
| CP-S2-59-054 | PATCH | FS | CONFIRMED reservation for another room; future | 200 | **Passed** |
| CP-S2-59-055 | PUT | M | CONFIRMED reservation for another room; future | 200 | **Passed** |
| CP-S2-59-056 | PUT | FS | CONFIRMED reservation for another room; future | 200 | **Passed** |
| CP-S2-59-057 | PATCH | M | CANCELLED + COMPLETED + CONFIRMED; one active future reservation | 409 | **Passed** |
| CP-S2-59-058 | PATCH | FS | CANCELLED + COMPLETED + CONFIRMED; one active future reservation | 409 | **Passed** |
| CP-S2-59-059 | PUT | M | CANCELLED + COMPLETED + CONFIRMED; one active future reservation | 409 | **Passed** |
| CP-S2-59-060 | PUT | FS | CANCELLED + COMPLETED + CONFIRMED; one active future reservation | 409 | **Passed** |
| CP-S2-59-061 | PATCH | M | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-062 | PATCH | FS | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-063 | PUT | M | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-064 | PUT | FS | Concurrent creation of a future reservation | 200/409 | **Passed** |

</details>

---