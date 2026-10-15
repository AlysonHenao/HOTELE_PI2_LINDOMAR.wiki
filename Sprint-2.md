# Sprint 2 - MVP 

## 1. Goal and Deliverables

**Sprint goal proposed for team consolidation:** improve Hotel Lindomar's reservation management, permissions, and staff operations, verify the implemented rules through automated tests, and prepare the usability protocol for execution during Sprint 3.

The delivery is organized around the Sprint 2 master document. The Wiki records implemented functionality, test evidence, measured coverage, and planned usability activities.

| Master Document Deliverable | Location | Evidence Status |
|---|---|---|
| Software product committed for Sprint 2 | Section 2 | Development integrated in the evaluated base; client acceptance requires its corresponding record |
| Updates to previous documents | Section 3 | Required changes identified and organized |
| Updated backlog and Sprint closure | Section 4 | Issue status reviewed; two technical tasks remained open at the review snapshot |
| Second version of the business case | Section 6 | Qualitative update for team and client validation |
| Test cases designed and executed | Section 7 | Executed cases and visual evidence documented |
| Automated software tests | Section 8 | 153 invocations passed; separate happy-path and alternative-flow methods; measured JaCoCo coverage |
| Usability testing protocol | Sections 5 and 9 | Assigned roles, defined platform, tentative dates, hypotheses, tasks, and metrics |
| Client and instructor presentation | Section 10 | Presentation content and coordination responsibility defined |

**Evaluation weights in the Sprint 2 master document:**

| Area | Weight |
|---|---:|
| Automated testing | 30% |
| Usability testing protocol | 20% |
| MVP V2 development | 30% |
| Presentation | 20% |

The master document is the reference for this delivery. The Week 11 teaching material contains a different distribution; that difference should be clarified with the instructor before calculating grades.

---

## 2. MVP V2 Development

### 2.1. Sprint Functionality

| Story | Implemented Functionality Observed in Code | Issue Status at Review | Reference |
|---|---|---|---|
| HU-06 | Room details before booking: features, amenities, configurable photo, availability, and date-based total | Closed | [Issue #6](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/6) |
| HU-11 | Policy-based cancellation, reservation history, date release, and refund entry | Closed | [Issue #11](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/11) |
| HU-24 | Role assignment, permission checks, and session revocation after an actual role change | Closed | [Issue #24](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/24) |
| HU-25 | Task assignment to employees with input validation | Closed | [Issue #25](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/25) |
| HU-26 | Employee access to their own assigned tasks | Closed | [Issue #26](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/26) |
| HU-27 | Starting pending tasks and protecting status transitions | Closed | [Issue #27](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/27) |
| HU-28 | Completing own in-progress tasks, completion timestamp, and optional photo | Closed | [Issue #28](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/28) |
| HU-34 | Room-status indicators and occupancy percentage, including empty inventory | Closed | [Issue #34](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/34) |
| Bug #59 | Rejecting removal from service when a room has active reservations | Closed | [Issue #59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |

The implementation also retains automatic room preparation tasks on booking and housekeeping tasks when a room becomes vacant. These are documented code behaviors; they are not presented as additional newly committed stories.

### 2.2. Relevant Business Rules

- Cancellation is allowed before 13:00 on the arrival date, two hours before the 15:00 check-in, using `America/Bogota`.
- A refund is recorded internally for the reservation's original amount. No payment gateway transaction is evidenced by this implementation.
- An actual role change revokes previous sessions.
- Administrators cannot change their own role.
- A `CONFIRMED` or `CHECKED_IN` reservation with check-out later than today prevents the room from changing to `MAINTENANCE` or `OUT_OF_SERVICE`.
- Both PATCH and PUT enforce the active-reservation restriction and return HTTP `409` when a conflict exists.
- Staff tasks follow `PENDING → IN_PROGRESS → DONE`.
- Task ownership and user role are validated on the server.

### 2.3. Integration and Execution

Development contributions were integrated through:

- [PR #74](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/74).
- [PR #75](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/75).

Evaluated base:

[Repository at the reviewed commit](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/f88be968e19c117b477337edee507d394b94fc8f)

From the repository root, with Docker available:

```bash
docker compose up --build -d --wait
docker compose ps
```

Default application addresses:

| Component | Address |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8080 |

These are reproduction instructions. They do not represent an additional Docker execution performed for the October 15 backend verification.

### 2.4. MVP Visual Evidence

The following images are existing development evidence from the evaluated repository.

#### MVP-E01 — HU-06: Room Details

The screen presents room details before booking. The unavailable-photo message is displayed when no image has been configured.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu06-detalle.png" alt="MVP-E01 - HU-06 - Room details" width="900"></p>

#### MVP-E02 — HU-11: Cancelled Reservation Retained in History

The cancelled reservation remains visible in the history. Backend assertions separately verify date release and the refund entry.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu11-cancelada.png" alt="MVP-E02 - HU-11 - Cancelled reservation" width="900"></p>

#### MVP-E03 — HU-24: Roles and Permissions

The interface provides the administrator's role-management functionality. Server-side authorization and session revocation are verified through automated tests.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu24-roles.png" alt="MVP-E03 - HU-24 - Roles and permissions" width="900"></p>

---

## 3. Updates to Previous Documents

| Document | Required Update | Completion Criterion |
|---|---|---|
| Sprint 0: scope and limitations | Review earlier limitations concerning passwords, authorization, and reservations against the current implementation | Preserve historical context and distinguish progress by version |
| Sprint 1: CP-19 | Preserve the original failed result and reference the Sprint 2 verification | Keep the original finding and the subsequent verification traceable |
| HU-06 documentation | Correct the association between Bug #59 and photographs | Identify #59 as the room-status and active-reservation issue associated with HU-18/CA-02/CP-19 |
| Automated testing strategy | Update independent test separation, JaCoCo configuration, execution totals, and coverage | Use actual source methods, Surefire results, and JaCoCo counters |
| Business case V1 | Use the previous business case as the baseline for V2 | Distinguish proposed benefits from measured outcomes |

The October 15 update resolves the previously identified test-separation and unmeasured-coverage gaps.

---

## 4. Backlog and Sprint Closure

The following statuses refer to the repository review snapshot of October 14, 2026.

| Item | GitHub Status at Review | Verified Situation / Remaining Action |
|---|---|---|
| TT-03 / #70 | Open | PR CI exists. JaCoCo has now been configured and verified locally. Required-check enforcement still needs verifiable repository configuration |
| TT-04 / #71 | Closed | Recorded checks passed Checkstyle, Spotless, ESLint, and Prettier |
| TT-05 / #72 | Open | Full redesign, mobile adaptation, and accessibility require their specific acceptance evidence |
| Eight Sprint stories and Bug #59 | Closed | Their implementation and tests are documented; issue closure alone does not establish client acceptance |
| Additional 64-scenario regression suite | Prepared and executed locally | Integration into the shared repository remains a separate action |
| Independent staff test methods | Implemented and executed locally | Staff suite expanded from 7 to 13 independent methods |
| JaCoCo configuration | Implemented and verified locally | HTML, XML, and CSV reports generated successfully |

At the review snapshot, 12 issues carried the Sprint 2 label: 10 were closed and 2 remained open.

Remaining closure actions:

1. Integrate the local test and Maven configuration changes intended for delivery.
2. Resolve or replan TT-03 and TT-05 with justification.
3. Verify repository rulesets or branch protection where merge blocking is required.
4. Update the project board.
5. Retain actual client acceptance and presentation evidence.
6. Publish the technical evidence where the evaluator can access it.

---

## 5. Assigned Roles and Tentative Sprint 3 Schedule

### 5.1. Team Responsibilities

| Role | Assigned Team Member | Responsibility |
|---|---|---|
| Moderator and protocol owner | Emily Cardona | Read neutral scenarios, conduct interviews, and collect perceived ease |
| Observer and QA recorder | Fabiola Valencia | Time tasks; record outcomes, errors, assistance, and findings; consolidate evidence |
| Guest-flow technical support | Julián Jiménez | Prepare room, booking, cancellation, and guest-account fixtures |
| Staff/admin technical support | José Luis Restrepo | Prepare task workflow, permissions, and occupancy fixtures; reset test data |
| Session coordinator and client liaison | Alyson Henao | Coordinate recruitment, manage Google Meet, obtain recording authorization, and organize evidence |

The assignments follow the team's development, UX/testing, and coordination responsibilities documented in the [task-allocation chat](https://gemini.google.com/share/ef798c456484?skid=08267e90-306a-4f01-a40b-f739e762ea4e).

Moderator, observer, and session duties are concrete planning assignments for this protocol. They do not establish that participants have already accepted invitations or attended sessions.

### 5.2. Platform

**Selected platform: Google Meet with participant screen sharing and consent-based recording.**

Alyson Henao coordinates the meeting and screen/audio capture. Local screen recording can be used without depending on a paid Google Meet recording feature.

Participants may decline recording and still participate through observer notes. Participation consent and recording consent are obtained separately.

### 5.3. Tentative Sprint 3 Calendar

**Time zone: America/Bogota — UTC−5.**

| Date | Time | Activity | Responsible |
|---|---|---|---|
| October 19, 2026 | 17:00–18:00 | Recruitment coordination, invitations, consent materials, and environment preparation | Alyson Henao, Julián Jiménez, and José Luis Restrepo |
| October 20, 2026 | 17:00–17:30 | Internal pilot: check scenarios, fixtures, timing, and recording | Emily Cardona and Fabiola Valencia |
| October 21, 2026 | 15:00–17:30 | Five guest sessions, up to 30 minutes each | Emily Cardona and Fabiola Valencia |
| October 22, 2026 | 15:00–17:30 | Five employee sessions, up to 30 minutes each | Emily Cardona and Fabiola Valencia |
| October 23, 2026 | 15:00–17:30 | Five administrator sessions, up to 30 minutes each | Emily Cardona and Fabiola Valencia |
| October 26, 2026 | 17:00–18:00 | Analyze metrics, observations, and issue severity | Fabiola Valencia and Emily Cardona |
| October 27, 2026 | 17:00–18:00 | Consolidate the usability report and review findings with the team | Alyson Henao and the team |

These dates are a **tentative execution plan**. They are not completed sessions, confirmed participant availability, calendar bookings, or a statement of the official Sprint 3 start and end dates.

Alyson Henao owns schedule coordination and records any changes. The proposed 15 participants are a recruitment target; actual attendance will be documented during execution.

---

## 6. Second Version of the Business Case

**Status:** qualitative update based on the observed MVP. Team and client validation is required before presenting it as an approved business case.

Baseline:

[Sprint 1 business case](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Sprint-1)

### 6.1. Problem and Beneficiaries

Hotel Lindomar aims to centralize reservation management, availability, and internal staff tasks.

The main user profiles are:

- Guests.
- Employees.
- Administrators.

The independent-hotel segment of 20 to 40 rooms remains a project assumption. This review does not establish market size or validate commercial demand.

### 6.2. Value Proposition Evolution

| MVP V2 Improvement | Need Addressed | Expected Benefit |
|---|---|---|
| Room details and date-based availability | Make an informed booking decision | Reduce uncertainty during room selection |
| Cancellation with history and rules | Manage changes of plans | Improve reservation traceability |
| Role assignment and session revocation | Define responsibilities and permissions | Reduce unauthorized access to operations |
| Assigned tasks and progress states | Coordinate daily work | Improve responsibility and progress tracking |
| Occupancy by room status | Understand operational inventory | Support administrative decisions |
| Bug #59 protection | Preserve consistency between reservations and room status | Prevent rooms with active reservations from being removed from service |

These benefits are expected outcomes. They have not been measured with actual users in this delivery.

### 6.3. Feasibility and Validation Needs

The implementation uses a web frontend, a Spring Boot API, and PostgreSQL for deployment. Automated integration tests use H2 in PostgreSQL mode.

| Aspect | Information Required for Validation |
|---|---|
| Costs | Development, infrastructure, maintenance, training, and support, with a defined period and sources |
| Benefits | Baseline task times, error rates, and subsequent measurements |
| Commercial model | Whether the solution will operate internally, under a license, or as a service |
| Client validation | Actual feedback, acceptance decisions, and required adjustments |
| Operational risks | Adoption, data integrity, backups, access control, and production operation |
| Continuation decision | Evidence supporting continuation, adjustment, or scope changes |

No unsupported revenue, prices, ROI, or improvement percentages are included.

---

## 7. Test Cases Designed and Executed

**Backend automated execution:** October 15, 2026.

**Browser evidence:** October 14, 2026.

The execution uses the reviewed base plus the local Bug #59 regression suite, independent staff test methods, and JaCoCo configuration.

The `CP-S2-W-*` identifiers organize this report. They do not introduce new acceptance criteria or replace existing team identifiers.

| Case | Story / Flow | Verification | Result / Executable Evidence |
|---|---|---|---|
| CP-S2-W-01 | HU-06 / Happy path | Query a room with valid dates and obtain details, nights, total, and availability | **Passed:** `roomDetailsContainCurrentInformationAndPeriodPrice` |
| CP-S2-W-02 | HU-06 / Alternative flow | Reject invalid dates or a missing room with HTTP 400/404 | **Passed:** `missingRoomAndInvalidDatesHaveExplicitErrors` |
| CP-S2-W-03 | HU-11 / Happy path | Cancel within the deadline, preserve history, release dates, and record one original-amount refund | **Passed:** `cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce` |
| CP-S2-W-04 | HU-11 / Alternative flow | Reject cancellation of started/completed stays without issuing a refund | **Passed:** `startedAndCompletedStaysCannotBeCancelledEvenByAdmin` |
| CP-S2-W-05 | HU-24 / Happy path | Change a role as administrator and revoke previous sessions | **Passed:** `adminCanAssignRolesAndAllOldSessionsAreRevoked` |
| CP-S2-W-06 | HU-24 / Alternative flow | Reject self-role changes and invalid roles/users | **Passed:** `roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers` |
| CP-S2-W-07 | HU-25 / Happy path | Assign a valid task to an employee and persist it as PENDING | **Passed:** `adminAssignsTaskToEmployee_HappyPath` |
| CP-S2-W-08 | HU-25 / Alternative flow | Reject assignment to an invalid role/employee or invalid fields | **Passed:** `taskAssignmentRejectsWrongRoleUnknownEmployeeAndInvalidFields_AlternativeFlow` |
| CP-S2-W-09 | HU-26 / Happy path | Return the employee's own tasks and exclude another employee's tasks | **Passed:** `employeeViewsOnlyOwnAssignedTasks_HappyPath` |
| CP-S2-W-10 | HU-26 / Alternative flow | Deny guest access to staff tasks | **Passed:** `guestCannotAccessStaffTasks_AlternativeFlow` |
| CP-S2-W-11 | HU-27 / Happy path | Start the authenticated employee's own pending task | **Passed:** `employeeStartsOwnPendingTask_HappyPath` |
| CP-S2-W-12 | HU-27 / Alternative flow | Reject prohibited transitions, another employee's task, and an unknown task | **Passed:** `employeeCannotSkipOrReverseTaskWorkflow_AlternativeFlow` |
| CP-S2-W-13 | HU-28 / Happy path | Complete an own in-progress task and return a completion timestamp | **Passed:** `employeeCompletesOwnInProgressTask_HappyPath` |
| CP-S2-W-14 | HU-28 / Alternative flow | Reject completion of pending tasks or another employee's task | **Passed:** `employeeCannotCompletePendingOrAnotherEmployeesTask_AlternativeFlow` |
| CP-S2-W-15 | HU-28 / Alternative flow | Reject completion of an already finished or missing task | **Passed:** `employeeCannotCompleteFinishedOrMissingTask_AlternativeFlow` |
| CP-S2-W-16 | HU-34 / Happy path | Return counts for five room states and calculate occupancy | **Passed:** `dashboardReportsEveryRoomStateAndTheOccupancyRate_HappyPath` |
| CP-S2-W-17 | HU-34 / Alternative flow | Return zero occupancy for an empty inventory | **Passed:** `dashboardUsesZeroOccupancyWhenThereAreNoRooms_AlternativeFlow` |
| CP-S2-W-18 | HU-34 / Alternative flow | Deny employee access to the administrator dashboard | **Passed:** `employeeCannotReadDashboard_AlternativeFlow` |
| CP-19 | HU-18 / CA-02 / Bug #59 | Reject removal from service while an active reservation exists and preserve the guest's reservation | **Passed locally:** QA-E01, QA-E02, and QA-E03 |

Room details, cancellation, and role tests belong to `Sprint2IntegrationTest`.

Task and dashboard tests belong to `StaffSprint2IntegrationTest`.

These rows summarize executed automated checks. They are not additional independent manual executions.

### 7.1. Bug #59 Background

Sprint 1 case CP-19 identified an inconsistency between operational room status and active reservations.

The Sprint 1 failed result remains historical evidence. Sprint 2 documents the verification of the corrected behavior.

The business-logic fix already existed in the evaluated base. The QA contribution adds exhaustive regression verification and execution evidence.

### 7.2. QA-E01 — Maintenance Attempt Rejected

**Preconditions:**

- Room `QA59` is available.
- A confirmed reservation exists for October 20–22, 2026.
- The administrator attempts to change the room to `MAINTENANCE`.

**Expected result:**

- HTTP `409`.
- A conflict message explains the active reservation.
- The room remains `AVAILABLE`.
- The reservation remains unchanged.

**Observed result: Passed.**

<p align="center"><img src="https://github.com/user-attachments/assets/f509f9d2-688e-4072-9dab-964eb62aeb7f" alt="QA-E01 - CP-19 - Maintenance attempt rejected" width="900"></p>

### 7.3. QA-E02 — Out-of-Service Attempt Rejected

**Action:** attempt to change the same room to `OUT_OF_SERVICE`.

**Expected result:**

- HTTP `409`.
- The original room status is preserved.
- The active reservation is preserved.

**Observed result: Passed.**

The identical final room status in the two screenshots represents two separate rejected attempts.

<p align="center"><img src="https://github.com/user-attachments/assets/21618172-f9a2-4fef-9bc3-9b1c6cb2725c" alt="QA-E02 - CP-19 - Out-of-service attempt rejected" width="900"></p>

### 7.4. QA-E03 — Guest Reservation Preserved

**Action:** after both rejected changes, the guest opens My Reservations.

**Expected result:** the reservation remains confirmed and consistent with a room that has not been removed from service.

**Observed result: Passed.**

<p align="center"><img src="https://github.com/user-attachments/assets/4b0d7c17-939a-46f5-9bdb-d854e6e5008e" alt="QA-E03 - CP-19 - Guest reservation preserved" width="900"></p>

The interface displayed the following Spanish message:

> La habitación tiene reservas activas. Reubica o cancela las reservas antes de retirarla del servicio.

English translation:

> The room has active reservations. Relocate or cancel the reservations before removing it from service.

### 7.5. CP-19 Execution Summary

| Verification | HTTP Result | Final Room Status | Final Reservation Status | Result |
|---|---|---|---|---|
| Change to MAINTENANCE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| Change to OUT_OF_SERVICE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| Guest checks My Reservations | Successful query | AVAILABLE, verified through the API | CONFIRMED | **Passed** |

The browser flow was executed using Playwright with a local frontend/API and synthetic test data.

---

## 8. Automated Software Testing

### 8.1. Automated Testing Strategy

| Functionality | Test Type | Justification |
|---|---|---|
| HU-06: room details and availability | Parameterized integration | Checks API responses, room information, calculations, and operational states |
| HU-11: cancellation and deadline | Integration and unit | Checks persistence, refunds, and temporal boundaries using a fixed clock |
| HU-24: roles and sessions | Integration | Checks server-side permissions and session revocation |
| HU-25 to HU-28: task workflow | Integration | Checks assignment, ownership, and transitions over persisted data |
| HU-34: occupancy | Integration | Checks room-status counts, occupancy calculation, and empty inventory |
| HU-18 / Bug #59 | Integration, parameterized, and concurrency | Checks both endpoints, statuses, dates, room isolation, and concurrent conflicts |
| CP-19 interface workflow | Playwright E2E | Checks the visible rejection message and subsequent guest reservation query |

Authorization is verified through the actual server validations, including `requireUser` calls.

No performance tests or sub-500 ms response-time results are claimed.

### 8.2. Strict Separation of Happy Path and Alternative Flow

**All eight Sprint 2 functionalities comply with the required strict separation. Each has at least one independently executable happy-path test and one independently executable alternative-flow test.**

The staff suite now contains **13 independent test methods**.

The following table identifies actual methods included in the successful October 15 execution.

| Functionality | Happy-Path Test | Independent Alternative-Flow Test | Suite |
|---|---|---|---|
| HU-06 | `roomDetailsContainCurrentInformationAndPeriodPrice` | `missingRoomAndInvalidDatesHaveExplicitErrors` | Sprint2IntegrationTest |
| HU-11 | `cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce` | `startedAndCompletedStaysCannotBeCancelledEvenByAdmin` | Sprint2IntegrationTest |
| HU-24 | `adminCanAssignRolesAndAllOldSessionsAreRevoked` | `roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers` | Sprint2IntegrationTest |
| HU-25 | `adminAssignsTaskToEmployee_HappyPath` | `employeeCannotAssignOperationalTasks_AlternativeFlow` | StaffSprint2IntegrationTest |
| HU-26 | `employeeViewsOnlyOwnAssignedTasks_HappyPath` | `guestCannotAccessStaffTasks_AlternativeFlow` | StaffSprint2IntegrationTest |
| HU-27 | `employeeStartsOwnPendingTask_HappyPath` | `employeeCannotSkipOrReverseTaskWorkflow_AlternativeFlow` | StaffSprint2IntegrationTest |
| HU-28 | `employeeCompletesOwnInProgressTask_HappyPath` | `employeeCannotCompletePendingOrAnotherEmployeesTask_AlternativeFlow` | StaffSprint2IntegrationTest |
| HU-34 | `dashboardReportsEveryRoomStateAndTheOccupancyRate_HappyPath` | `dashboardUsesZeroOccupancyWhenThereAreNoRooms_AlternativeFlow` | StaffSprint2IntegrationTest |

Additional independent alternative-flow methods verify:

- Invalid task assignees and fields.
- Completion of finished or missing tasks.
- Employee access to the administrator dashboard.

Bug #59 also retains separate accepted-change and rejected-conflict methods in `Bug59RegressionTest`.

The requirement is demonstrated through independent executable methods. Assertion counts and parameterized invocation totals are not used as substitutes for that separation.

### 8.3. Recorded Local Execution Results

**Command executed:**

```bash
mvn clean verify
```

**Execution date:** October 15, 2026.

**Build result:** `BUILD SUCCESS`.

| Suite | Invocations | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| Sprint1IntegrationTest | 37 | 0 | 0 | 0 |
| Sprint2IntegrationTest | 33 | 0 | 0 | 0 |
| StaffSprint2IntegrationTest | 13 | 0 | 0 | 0 |
| CancellationPolicyTest | 4 | 0 | 0 | 0 |
| HotelStoriesIntegrationTest | 2 | 0 | 0 | 0 |
| Bug59RegressionTest | 64 | 0 | 0 | 0 |
| **Total** | **153** | **0** | **0** | **0** |

The 153 invocations consist of:

- **89** invocations across the other five suites, including the separated staff tests.
- **64** Bug #59 regression invocations.

All six suites were rerun locally on October 15.

These results do not establish that the local changes have already been integrated into remote `main` or executed by remote CI.

#### Bug #59 Regression Groups

| Group | Invocations | Result |
|---|---:|---|
| Active reservations: two endpoints, two target statuses, two reservation statuses, and three periods | 24 | 24 passed |
| Nonconflicting conditions | 28 | 28 passed |
| Active reservation for another room | 4 | 4 passed |
| One active reservation among inactive reservations | 4 | 4 passed |
| Concurrent booking creation and operational status change | 4 | 4 passed |
| **Total** | **64** | **64 passed** |

The fixed clock in this suite is June 10, 2030. This is a synthetic test date, separate from the actual execution date.

#### Quality Checks

| Check | Recorded Result | Execution |
|---|---|---|
| Backend tests | Passed | October 15 |
| Spotless | Passed | October 15 |
| Checkstyle | Passed, zero violations | October 15 |
| JaCoCo report generation | Passed | October 15 |
| Frontend lint | Passed | Retained October 14 execution |
| Frontend build | Passed | Retained October 14 execution |

H2 in PostgreSQL mode was used for the automated integration tests. This does not represent an actual PostgreSQL test execution.

### 8.4. Measured Backend Code Coverage

**Tool:** JaCoCo Maven Plugin `0.8.13`.

**Command:** `mvn clean verify`.

**Measurement date:** October 15, 2026.

| Metric | Covered | Missed | Total | Coverage |
|---|---:|---:|---:|---:|
| Lines | 769 | 223 | 992 | **77.52%** |
| Instructions | 3,447 | 838 | 4,285 | **80.44%** |

The percentages are calculated from the root-level counters in:

```text
backend/target/site/jacoco/jacoco.xml
```

Calculation:

```text
Line coverage = 769 / 992 × 100 = 77.52%

Instruction coverage = 3447 / 4285 × 100 = 80.44%
```

**Measurement scope:**

- Backend production code.
- 34 analyzed production classes.
- No custom coverage exclusions.
- No frontend coverage measurement.
- No enforced minimum coverage threshold.

#### Maven Configuration

The following plugin was added to `backend/pom.xml`:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.13</version>
    <executions>
        <execution>
            <id>jacoco-prepare-agent</id>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>jacoco-report</id>
            <phase>verify</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

`prepare-agent` attaches JaCoCo before the tests. The `report` goal generates the coverage report during `verify`.

#### Generated Artifacts

| Artifact | Generated Path | Purpose |
|---|---|---|
| HTML report | `backend/target/site/jacoco/index.html` | Interactive coverage inspection |
| XML report | `backend/target/site/jacoco/jacoco.xml` | Machine-readable coverage counters |
| CSV report | `backend/target/site/jacoco/jacoco.csv` | Tabular coverage data |
| Execution data | `backend/target/jacoco.exec` | Instrumented test execution data |
| Surefire reports | `backend/target/surefire-reports/TEST-*.xml` | Test results, identifiers, and durations |

The full generated report, execution data, XML test results, and Maven log are retained in the delivery evidence package.

### 8.5. CI and Additional Quality Checks

The [versioned workflow](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/.github/workflows/ci.yml) runs backend checks, frontend checks, and Docker image builds for pull requests targeting `main`.

In the [reviewed CI execution](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/38580167558), all three jobs succeeded.

That earlier run is separate from the October 15 local execution.

| Check | Verified Status |
|---|---|
| Static analysis | Configured and passed in the recorded local runs |
| PR tests | Configured for pull requests targeting `main` |
| JaCoCo | Configured locally and successfully generated HTML, XML, and CSV reports |
| Line coverage | 77.52% |
| Instruction coverage | 80.44% |
| Minimum coverage threshold | Not enforced |
| Merge blocking when checks fail | Repository protection/ruleset enforcement has not been verified |

### 8.6. Reproduction

From `backend`, with Java 21 and Maven:

```bash
mvn --batch-mode --no-transfer-progress clean verify
```

After a successful execution, open:

```text
target/site/jacoco/index.html
```

To run the Bug #59 regression suite separately:

```bash
mvn --batch-mode --no-transfer-progress -Dtest=Bug59RegressionTest test
```

From `frontend`:

```bash
npm ci
npm run lint
npm run build
```

### 8.7. Evidence Inventory

| Evidence | Contents |
|---|---|
| QA-E01 | Maintenance rejection screenshot |
| QA-E02 | Out-of-service rejection screenshot |
| QA-E03 | Guest reservation preserved screenshot |
| `CP19-navegador.json` | Browser/API responses and final statuses |
| `mvn-clean-verify.log` | October 15 Maven execution and build result |
| Six `TEST-*.xml` files | Results of all six suites |
| `Results_153_invocations.csv` | Individual execution records |
| Complete `jacoco/` folder | Generated HTML, XML, CSV, source views, and resources |
| `jacoco.exec` | Coverage execution data |
| Frontend logs | Retained lint and build results |

Raw artifacts are retained in the delivery package. This page does not claim that unpublished files are already available through public Wiki download links.

---

### Project References

- [Repository](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR).
- [Evaluated base version](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/f88be968e19c117b477337edee507d394b94fc8f).
- [Sprint 2 technical documentation](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/docs/SPRINT2.md).
- [Base Sprint2IntegrationTest](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/backend/src/test/java/co/lindomar/Sprint2IntegrationTest.java).
- [Base StaffSprint2IntegrationTest, before the local separation update](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/backend/src/test/java/co/lindomar/StaffSprint2IntegrationTest.java).
- [Bug #59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59).
- Team-provided Sprint 2 master document and Week 11 teaching material.

---

<details>
<summary>View all 64 executed Bug #59 scenarios</summary>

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
| CP-S2-59-053 | PATCH | M | Future CONFIRMED reservation for another room | 200 | **Passed** |
| CP-S2-59-054 | PATCH | FS | Future CONFIRMED reservation for another room | 200 | **Passed** |
| CP-S2-59-055 | PUT | M | Future CONFIRMED reservation for another room | 200 | **Passed** |
| CP-S2-59-056 | PUT | FS | Future CONFIRMED reservation for another room | 200 | **Passed** |
| CP-S2-59-057 | PATCH | M | CANCELLED + COMPLETED + one active future CONFIRMED reservation | 409 | **Passed** |
| CP-S2-59-058 | PATCH | FS | CANCELLED + COMPLETED + one active future CONFIRMED reservation | 409 | **Passed** |
| CP-S2-59-059 | PUT | M | CANCELLED + COMPLETED + one active future CONFIRMED reservation | 409 | **Passed** |
| CP-S2-59-060 | PUT | FS | CANCELLED + COMPLETED + one active future CONFIRMED reservation | 409 | **Passed** |
| CP-S2-59-061 | PATCH | M | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-062 | PATCH | FS | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-063 | PUT | M | Concurrent creation of a future reservation | 200/409 | **Passed** |
| CP-S2-59-064 | PUT | FS | Concurrent creation of a future reservation | 200/409 | **Passed** |

</details>

---

<details>
<summary>View all 153 executed invocations</summary>

| ID | Suite | Method / Parameterization | Result | Duration (s) |
|---|---|---|---|---:|
| EX-S2-001 | Bug59RegressionTest | `anotherRoomsBookingDoesNotBlockChange(String, RoomStatus)[1]` | **Passed** | 0.101 |
| EX-S2-002 | Bug59RegressionTest | `anotherRoomsBookingDoesNotBlockChange(String, RoomStatus)[2]` | **Passed** | 0.07 |
| EX-S2-003 | Bug59RegressionTest | `anotherRoomsBookingDoesNotBlockChange(String, RoomStatus)[3]` | **Passed** | 0.069 |
| EX-S2-004 | Bug59RegressionTest | `anotherRoomsBookingDoesNotBlockChange(String, RoomStatus)[4]` | **Passed** | 0.07 |
| EX-S2-005 | Bug59RegressionTest | `bookingAndOperationalChangeCannotBothSucceed(String, RoomStatus)[1]` | **Passed** | 0.125 |
| EX-S2-006 | Bug59RegressionTest | `bookingAndOperationalChangeCannotBothSucceed(String, RoomStatus)[2]` | **Passed** | 0.124 |
| EX-S2-007 | Bug59RegressionTest | `bookingAndOperationalChangeCannotBothSucceed(String, RoomStatus)[3]` | **Passed** | 0.124 |
| EX-S2-008 | Bug59RegressionTest | `bookingAndOperationalChangeCannotBothSucceed(String, RoomStatus)[4]` | **Passed** | 0.122 |
| EX-S2-009 | Bug59RegressionTest | `oneActiveBookingAmongInactiveBookingsStillBlocks(String, RoomStatus)[1]` | **Passed** | 0.065 |
| EX-S2-010 | Bug59RegressionTest | `oneActiveBookingAmongInactiveBookingsStillBlocks(String, RoomStatus)[2]` | **Passed** | 0.064 |
| EX-S2-011 | Bug59RegressionTest | `oneActiveBookingAmongInactiveBookingsStillBlocks(String, RoomStatus)[3]` | **Passed** | 0.064 |
| EX-S2-012 | Bug59RegressionTest | `oneActiveBookingAmongInactiveBookingsStillBlocks(String, RoomStatus)[4]` | **Passed** | 0.064 |
| EX-S2-013 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[1]` | **Passed** | 0.065 |
| EX-S2-014 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[2]` | **Passed** | 0.063 |
| EX-S2-015 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[3]` | **Passed** | 0.063 |
| EX-S2-016 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[4]` | **Passed** | 0.063 |
| EX-S2-017 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[5]` | **Passed** | 0.064 |
| EX-S2-018 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[6]` | **Passed** | 0.063 |
| EX-S2-019 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[7]` | **Passed** | 0.064 |
| EX-S2-020 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[8]` | **Passed** | 0.061 |
| EX-S2-021 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[9]` | **Passed** | 0.062 |
| EX-S2-022 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[10]` | **Passed** | 0.062 |
| EX-S2-023 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[11]` | **Passed** | 0.062 |
| EX-S2-024 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[12]` | **Passed** | 0.062 |
| EX-S2-025 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[13]` | **Passed** | 0.064 |
| EX-S2-026 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[14]` | **Passed** | 0.063 |
| EX-S2-027 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[15]` | **Passed** | 0.062 |
| EX-S2-028 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[16]` | **Passed** | 0.067 |
| EX-S2-029 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[17]` | **Passed** | 0.064 |
| EX-S2-030 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[18]` | **Passed** | 0.063 |
| EX-S2-031 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[19]` | **Passed** | 0.063 |
| EX-S2-032 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[20]` | **Passed** | 0.062 |
| EX-S2-033 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[21]` | **Passed** | 0.063 |
| EX-S2-034 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[22]` | **Passed** | 0.062 |
| EX-S2-035 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[23]` | **Passed** | 0.063 |
| EX-S2-036 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[24]` | **Passed** | 0.063 |
| EX-S2-037 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[25]` | **Passed** | 0.061 |
| EX-S2-038 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[26]` | **Passed** | 0.063 |
| EX-S2-039 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[27]` | **Passed** | 0.063 |
| EX-S2-040 | Bug59RegressionTest | `allowsNonConflictingChange(String, RoomStatus, ReservationStatus, int, int)[28]` | **Passed** | 0.063 |
| EX-S2-041 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[1]` | **Passed** | 0.124 |
| EX-S2-042 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[2]` | **Passed** | 0.121 |
| EX-S2-043 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[3]` | **Passed** | 0.122 |
| EX-S2-044 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[4]` | **Passed** | 0.123 |
| EX-S2-045 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[5]` | **Passed** | 0.123 |
| EX-S2-046 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[6]` | **Passed** | 0.123 |
| EX-S2-047 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[7]` | **Passed** | 0.121 |
| EX-S2-048 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[8]` | **Passed** | 0.117 |
| EX-S2-049 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[9]` | **Passed** | 0.123 |
| EX-S2-050 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[10]` | **Passed** | 0.117 |
| EX-S2-051 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[11]` | **Passed** | 0.121 |
| EX-S2-052 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[12]` | **Passed** | 0.12 |
| EX-S2-053 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[13]` | **Passed** | 0.117 |
| EX-S2-054 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[14]` | **Passed** | 0.125 |
| EX-S2-055 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[15]` | **Passed** | 0.118 |
| EX-S2-056 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[16]` | **Passed** | 0.118 |
| EX-S2-057 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[17]` | **Passed** | 0.12 |
| EX-S2-058 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[18]` | **Passed** | 0.122 |
| EX-S2-059 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[19]` | **Passed** | 0.117 |
| EX-S2-060 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[20]` | **Passed** | 0.117 |
| EX-S2-061 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[21]` | **Passed** | 0.119 |
| EX-S2-062 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[22]` | **Passed** | 0.12 |
| EX-S2-063 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[23]` | **Passed** | 0.119 |
| EX-S2-064 | Bug59RegressionTest | `blocksConflictAndPreservesGuestReservation(String, RoomStatus, ReservationStatus, int, int)[24]` | **Passed** | 0.116 |
| EX-S2-065 | CancellationPolicyTest | `twoHourDeadlineUsesHotelTimezoneAndRejectsAtTheCutoff(String, boolean)[1]` | **Passed** | 0.002 |
| EX-S2-066 | CancellationPolicyTest | `twoHourDeadlineUsesHotelTimezoneAndRejectsAtTheCutoff(String, boolean)[2]` | **Passed** | 0.001 |
| EX-S2-067 | CancellationPolicyTest | `twoHourDeadlineUsesHotelTimezoneAndRejectsAtTheCutoff(String, boolean)[3]` | **Passed** | 0.0 |
| EX-S2-068 | CancellationPolicyTest | `twoHourDeadlineUsesHotelTimezoneAndRejectsAtTheCutoff(String, boolean)[4]` | **Passed** | 0.0 |
| EX-S2-069 | HotelStoriesIntegrationTest | `logoutRevokesTheServerSession` | **Passed** | 0.064 |
| EX-S2-070 | HotelStoriesIntegrationTest | `completesReservationViewingAndPhotoEvidenceStories` | **Passed** | 0.207 |
| EX-S2-071 | Sprint1IntegrationTest | `roomSearchReturnsAllDetailsNeededBeforeBooking` | **Passed** | 0.006 |
| EX-S2-072 | Sprint1IntegrationTest | `adminCanPersistEveryStatusAndUnavailableRoomsCannotBeBooked(RoomStatus)[1]` | **Passed** | 0.071 |
| EX-S2-073 | Sprint1IntegrationTest | `adminCanPersistEveryStatusAndUnavailableRoomsCannotBeBooked(RoomStatus)[2]` | **Passed** | 0.121 |
| EX-S2-074 | Sprint1IntegrationTest | `adminCanPersistEveryStatusAndUnavailableRoomsCannotBeBooked(RoomStatus)[3]` | **Passed** | 0.126 |
| EX-S2-075 | Sprint1IntegrationTest | `adminCanPersistEveryStatusAndUnavailableRoomsCannotBeBooked(RoomStatus)[4]` | **Passed** | 0.12 |
| EX-S2-076 | Sprint1IntegrationTest | `adminCanPersistEveryStatusAndUnavailableRoomsCannotBeBooked(RoomStatus)[5]` | **Passed** | 0.119 |
| EX-S2-077 | Sprint1IntegrationTest | `cancelledReservationsDoNotBlockSearchAndFiltersStillCombine` | **Passed** | 0.006 |
| EX-S2-078 | Sprint1IntegrationTest | `guestCannotReadAdministratorEndpoints` | **Passed** | 0.061 |
| EX-S2-079 | Sprint1IntegrationTest | `adminCanEditPermittedRoomInformationAndInventoryReflectsIt` | **Passed** | 0.06 |
| EX-S2-080 | Sprint1IntegrationTest | `registrationHashesCredentialsNormalizesEmailAndKeepsGuestRole` | **Passed** | 0.235 |
| EX-S2-081 | Sprint1IntegrationTest | `bcryptRejectsOversizedUtf8PasswordsAndSeedPasswordsAreHashed` | **Passed** | 0.223 |
| EX-S2-082 | Sprint1IntegrationTest | `nonAdminsCannotChangeStatusOrPromoteThemselves(String)[1]` | **Passed** | 0.062 |
| EX-S2-083 | Sprint1IntegrationTest | `nonAdminsCannotChangeStatusOrPromoteThemselves(String)[2]` | **Passed** | 0.061 |
| EX-S2-084 | Sprint1IntegrationTest | `searchRejectsOneMissingDate(String)[1]` | **Passed** | 0.001 |
| EX-S2-085 | Sprint1IntegrationTest | `searchRejectsOneMissingDate(String)[2]` | **Passed** | 0.001 |
| EX-S2-086 | Sprint1IntegrationTest | `statusRequiresAuthenticationAndValidExistingRoom` | **Passed** | 0.064 |
| EX-S2-087 | Sprint1IntegrationTest | `adminReservationListRequiresAdminAndContainsCompleteReservationData` | **Passed** | 0.173 |
| EX-S2-088 | Sprint1IntegrationTest | `searchRejectsMalformedDatesButPreservesUndatedCatalog` | **Passed** | 0.004 |
| EX-S2-089 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[1]` | **Passed** | 0.004 |
| EX-S2-090 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[2]` | **Passed** | 0.003 |
| EX-S2-091 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[3]` | **Passed** | 0.003 |
| EX-S2-092 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[4]` | **Passed** | 0.003 |
| EX-S2-093 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[5]` | **Passed** | 0.002 |
| EX-S2-094 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[6]` | **Passed** | 0.003 |
| EX-S2-095 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[7]` | **Passed** | 0.002 |
| EX-S2-096 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[8]` | **Passed** | 0.002 |
| EX-S2-097 | Sprint1IntegrationTest | `searchHandlesOverlapsAndAllowsAdjacentStays(int, int, boolean)[9]` | **Passed** | 0.002 |
| EX-S2-098 | Sprint1IntegrationTest | `legacyPasswordMigrationIsIdempotent` | **Passed** | 0.111 |
| EX-S2-099 | Sprint1IntegrationTest | `registrationRejectsInvalidFields(String)[1]` | **Passed** | 0.002 |
| EX-S2-100 | Sprint1IntegrationTest | `registrationRejectsInvalidFields(String)[2]` | **Passed** | 0.001 |
| EX-S2-101 | Sprint1IntegrationTest | `registrationRejectsInvalidFields(String)[3]` | **Passed** | 0.001 |
| EX-S2-102 | Sprint1IntegrationTest | `registrationRejectsInvalidFields(String)[4]` | **Passed** | 0.001 |
| EX-S2-103 | Sprint1IntegrationTest | `registrationRejectsInvalidFields(String)[5]` | **Passed** | 0.0 |
| EX-S2-104 | Sprint1IntegrationTest | `adminCanCreateAValidatedRoomAndSeeItInInventory` | **Passed** | 0.06 |
| EX-S2-105 | Sprint1IntegrationTest | `searchRejectsPastEqualAndReversedDates(int, int)[1]` | **Passed** | 0.001 |
| EX-S2-106 | Sprint1IntegrationTest | `searchRejectsPastEqualAndReversedDates(int, int)[2]` | **Passed** | 0.001 |
| EX-S2-107 | Sprint1IntegrationTest | `searchRejectsPastEqualAndReversedDates(int, int)[3]` | **Passed** | 0.001 |
| EX-S2-108 | Sprint2IntegrationTest | `roomDeletionCannotOrphanAReservationAndBreakItsCancellation` | **Passed** | 0.146 |
| EX-S2-109 | Sprint2IntegrationTest | `adminUpdateUsesSamePolicyAndCannotResurrectOrMoveAnExpiredReservation` | **Passed** | 0.083 |
| EX-S2-110 | Sprint2IntegrationTest | `reservationCreationCannotOverwriteAnExistingId` | **Passed** | 0.073 |
| EX-S2-111 | Sprint2IntegrationTest | `demotionRevokesAdminAccessAndNoOpRoleChangeKeepsSessions` | **Passed** | 0.264 |
| EX-S2-112 | Sprint2IntegrationTest | `noEmployeesDoesNotPreventValidReservationAndCancellation` | **Passed** | 0.14 |
| EX-S2-113 | Sprint2IntegrationTest | `reservationAutomaticallyAssignsPreparationTaskToLeastBusyEmployee` | **Passed** | 0.131 |
| EX-S2-114 | Sprint2IntegrationTest | `cancelTodayBeforeOnePmReleasesItsRoom` | **Passed** | 0.067 |
| EX-S2-115 | Sprint2IntegrationTest | `cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce` | **Passed** | 0.09 |
| EX-S2-116 | Sprint2IntegrationTest | `missingRoomAndInvalidDatesHaveExplicitErrors` | **Passed** | 0.006 |
| EX-S2-117 | Sprint2IntegrationTest | `detailsRespectEveryOperationalStatus(RoomStatus)[1]` | **Passed** | 0.016 |
| EX-S2-118 | Sprint2IntegrationTest | `detailsRespectEveryOperationalStatus(RoomStatus)[2]` | **Passed** | 0.003 |
| EX-S2-119 | Sprint2IntegrationTest | `detailsRespectEveryOperationalStatus(RoomStatus)[3]` | **Passed** | 0.002 |
| EX-S2-120 | Sprint2IntegrationTest | `detailsRespectEveryOperationalStatus(RoomStatus)[4]` | **Passed** | 0.003 |
| EX-S2-121 | Sprint2IntegrationTest | `detailsRespectEveryOperationalStatus(RoomStatus)[5]` | **Passed** | 0.002 |
| EX-S2-122 | Sprint2IntegrationTest | `roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers` | **Passed** | 0.072 |
| EX-S2-123 | Sprint2IntegrationTest | `startedAndCompletedStaysCannotBeCancelledEvenByAdmin(ReservationStatus)[1]` | **Passed** | 0.127 |
| EX-S2-124 | Sprint2IntegrationTest | `startedAndCompletedStaysCannotBeCancelledEvenByAdmin(ReservationStatus)[2]` | **Passed** | 0.122 |
| EX-S2-125 | Sprint2IntegrationTest | `vacatingRoomAutomaticallyAssignsOneHousekeepingTask` | **Passed** | 0.07 |
| EX-S2-126 | Sprint2IntegrationTest | `expiredSessionAndMissingRoleNeverGrantAccess` | **Passed** | 0.12 |
| EX-S2-127 | Sprint2IntegrationTest | `restrictedRolesCannotReadOrWriteAdministrativeResources(String)[1]` | **Passed** | 0.077 |
| EX-S2-128 | Sprint2IntegrationTest | `restrictedRolesCannotReadOrWriteAdministrativeResources(String)[2]` | **Passed** | 0.069 |
| EX-S2-129 | Sprint2IntegrationTest | `adminCanAssignRolesAndAllOldSessionsAreRevoked` | **Passed** | 0.304 |
| EX-S2-130 | Sprint2IntegrationTest | `simultaneousCancellationsCreateExactlyOneRefund` | **Passed** | 0.083 |
| EX-S2-131 | Sprint2IntegrationTest | `cancellingFutureStayNeverClearsCurrentOccupancyOrManualBlocks(RoomStatus)[1]` | **Passed** | 0.066 |
| EX-S2-132 | Sprint2IntegrationTest | `cancellingFutureStayNeverClearsCurrentOccupancyOrManualBlocks(RoomStatus)[2]` | **Passed** | 0.064 |
| EX-S2-133 | Sprint2IntegrationTest | `cancellingFutureStayNeverClearsCurrentOccupancyOrManualBlocks(RoomStatus)[3]` | **Passed** | 0.064 |
| EX-S2-134 | Sprint2IntegrationTest | `cancellingFutureStayNeverClearsCurrentOccupancyOrManualBlocks(RoomStatus)[4]` | **Passed** | 0.062 |
| EX-S2-135 | Sprint2IntegrationTest | `cancelledOrCompletedReservationsAllowOperationalBlock` | **Passed** | 0.066 |
| EX-S2-136 | Sprint2IntegrationTest | `cancellationRequiresOwnershipRoleAndValidSession` | **Passed** | 0.244 |
| EX-S2-137 | Sprint2IntegrationTest | `completingOnCheckoutDayReleasesRoomWithoutRefund` | **Passed** | 0.064 |
| EX-S2-138 | Sprint2IntegrationTest | `operationalBlockCannotLeaveActiveReservationConfirmed(RoomStatus)[1]` | **Passed** | 0.066 |
| EX-S2-139 | Sprint2IntegrationTest | `operationalBlockCannotLeaveActiveReservationConfirmed(RoomStatus)[2]` | **Passed** | 0.065 |
| EX-S2-140 | Sprint2IntegrationTest | `roomDetailsContainCurrentInformationAndPeriodPrice` | **Passed** | 0.007 |
| EX-S2-141 | StaffSprint2IntegrationTest | `employeeViewsOnlyOwnAssignedTasks_HappyPath` | **Passed** | 0.492 |
| EX-S2-142 | StaffSprint2IntegrationTest | `taskAssignmentRejectsWrongRoleUnknownEmployeeAndInvalidFields_AlternativeFlow` | **Passed** | 0.222 |
| EX-S2-143 | StaffSprint2IntegrationTest | `employeeCannotCompletePendingOrAnotherEmployeesTask_AlternativeFlow` | **Passed** | 0.129 |
| EX-S2-144 | StaffSprint2IntegrationTest | `employeeCannotSkipOrReverseTaskWorkflow_AlternativeFlow` | **Passed** | 0.246 |
| EX-S2-145 | StaffSprint2IntegrationTest | `guestCannotAccessStaffTasks_AlternativeFlow` | **Passed** | 0.06 |
| EX-S2-146 | StaffSprint2IntegrationTest | `employeeCannotCompleteFinishedOrMissingTask_AlternativeFlow` | **Passed** | 0.121 |
| EX-S2-147 | StaffSprint2IntegrationTest | `employeeCannotAssignOperationalTasks_AlternativeFlow` | **Passed** | 0.062 |
| EX-S2-148 | StaffSprint2IntegrationTest | `dashboardReportsEveryRoomStateAndTheOccupancyRate_HappyPath` | **Passed** | 0.092 |
| EX-S2-149 | StaffSprint2IntegrationTest | `employeeCannotReadDashboard_AlternativeFlow` | **Passed** | 0.062 |
| EX-S2-150 | StaffSprint2IntegrationTest | `adminAssignsTaskToEmployee_HappyPath` | **Passed** | 0.068 |
| EX-S2-151 | StaffSprint2IntegrationTest | `dashboardUsesZeroOccupancyWhenThereAreNoRooms_AlternativeFlow` | **Passed** | 0.066 |
| EX-S2-152 | StaffSprint2IntegrationTest | `employeeCompletesOwnInProgressTask_HappyPath` | **Passed** | 0.063 |
| EX-S2-153 | StaffSprint2IntegrationTest | `employeeStartsOwnPendingTask_HappyPath` | **Passed** | 0.062 |

</details>