# Sprint 2

## 1. Sprint 2 Development

### 1.1. Sprint Functionality

| Story | Implemented functionality | Issue | Status |
|---|---|---|---|
| HU-06 | Room details before booking: features, amenities, configurable photo, availability, and total price based on dates | [#6](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/6) | Closed |
| HU-11 | Cancellation according to policy, booking history, release of dates, and refund recording | [#11](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/11) | Closed |
| HU-24 | Role assignment, permission checks, and session revocation after an actual role change | [#24](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/24) | Closed |
| HU-25 | Task assignment to employees with data validation | [#25](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/25) | Closed |
| HU-26 | Employees can view their own assigned tasks | [#26](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/26) | Closed |
| HU-27 | Starting pending tasks and enforcing valid status transitions | [#27](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/27) | Closed |
| HU-28 | Completing employees’ own in-progress tasks, with a completion date and an optional photo | [#28](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/28) | Closed |
| HU-34 | Room status indicators and occupancy percentage, including an empty room inventory | [#34](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/34) | Closed |
| Bug #59 | Preventing a room with active bookings from being taken out of service | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) | Closed |

Additionally, the system retains the automatic creation of room preparation tasks when a booking is made and cleaning tasks when a room becomes vacant. This behavior is not part of the stories committed to in this Sprint.

### 1.2. Implemented Business Rules

- **Cancellation:** allowed until 13:00 on the arrival date, two hours before the 15:00 check-in time, in the `America/Bogota` time zone. This is a prototype rule pending client approval.
- **Refund:** an internal financial record for the original booking amount. There is no payment gateway integration.
- **Roles:** an actual role change revokes the user’s previous sessions. Administrators cannot change their own role.
- **Rooms (Bug #59):** if a `CONFIRMED` or `CHECKED_IN` booking has a check-out date later than today, the room cannot be changed to `MAINTENANCE` or `OUT_OF_SERVICE`, through either PATCH or PUT (HTTP 409).
- **Tasks:** the workflow is `PENDING → IN_PROGRESS → DONE`. Role and task ownership are validated on the server.

### 1.3. Integration and Execution

The Sprint code was merged into `main` through [PR #74](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/74) and [PR #75](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/75).

To start the system, run the following from the repository root with Docker installed:

```bash
docker compose up --build -d --wait
docker compose ps
```

- Frontend: `http://localhost:3000`
- API: `http://localhost:8080`

The prerequisites and demo accounts are documented in the repository’s README.

### 1.4. MVP Visual Evidence

#### MVP-E01 – HU-06: Room Details

Shows the message displayed when the room has no configured photo.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu06-detalle.png" alt="MVP-E01 - HU-06 - Room details" width="900"></p>

#### MVP-E02 – HU-11: Cancelled Booking Retained in the History

Shows the booking’s visible status; the financial record is verified in the backend tests.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu11-cancelada.png" alt="MVP-E02 - HU-11 - Cancelled booking" width="900"></p>

#### MVP-E03 – HU-24: Roles and Permissions

Authorization is verified on the server through integration tests; the screenshot only shows the interface.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu24-roles.png" alt="MVP-E03 - HU-24 - Roles and permissions" width="900"></p>

---

## 2. Designed and Executed Test Cases

**Recorded execution:** October 14, 2026, using the specified base version plus the local extension for Bug #59.

The `CP-S2-W-*` identifiers organize this Sprint’s test cases and link them to the automated tests that execute them. The complete steps and assertions are available in the test source code.

| Case | Story / rule | Steps and expected result | Result and corresponding test |
|---|---|---|---|
| CP-S2-W-01 | HU-06, details | Retrieve a room with valid dates; obtain features, number of nights, total price, and availability | **Passed:** `roomDetailsContainCurrentInformationAndPeriodPrice` |
| CP-S2-W-02 | HU-06, alternative flow | Query with invalid dates or a nonexistent room; reject with 400/404 | **Passed:** `missingRoomAndInvalidDatesHaveExplicitErrors` |
| CP-S2-W-03 | HU-11, cancellation | Cancel within the deadline; preserve history, release dates, and record a refund for the original amount | **Passed:** `cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce` |
| CP-S2-W-04 | HU-11, alternative flow | Attempt to cancel a stay that has started or been completed; reject without a refund | **Passed:** `startedAndCompletedStaysCannotBeCancelledEvenByAdmin` |
| CP-S2-W-05 | HU-24, roles | Change a role as an administrator and verify that previous sessions are revoked | **Passed:** `adminCanAssignRolesAndAllOldSessionsAreRevoked` |
| CP-S2-W-06 | HU-24, alternative flow | Attempt to change one’s own role or use invalid roles; reject | **Passed:** `roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers` |
| CP-S2-W-07 | HU-25 | Assign a valid task to an employee; its status is `PENDING` | **Passed:** `adminAssignsOnlyValidTasksToEmployees` |
| CP-S2-W-08 | HU-25, alternative flow | Assign a task to an invalid role or employee, or submit invalid data; reject | **Passed:** `taskAssignmentRejectsWrongRoleUnknownEmployeeAndInvalidFields` |
| CP-S2-W-09 | HU-26 | Retrieve an employee’s own tasks; include their tasks, exclude others’ tasks, and deny access to guests | **Passed:** `employeeViewsOnlyOwnAssignedTasks` (multiple scenarios in one method) |
| CP-S2-W-10 | HU-27 | Start one’s own task; prevent skipped or reversed status transitions and changes to other employees’ tasks | **Passed:** `employeeCanStartOwnPendingTaskButCannotSkipOrReverseTheWorkflow` (multiple scenarios in one method) |
| CP-S2-W-11 | HU-28 | Complete one’s own in-progress task; prevent completing pending tasks, other employees’ tasks, or already completed tasks | **Passed:** `employeeCompletesOnlyAnOwnInProgressTaskAndCannotCompleteItTwice` (multiple scenarios in one method) |
| CP-S2-W-12 | HU-34 | Retrieve all five room statuses and the calculated occupancy rate | **Passed:** `dashboardReportsEveryRoomStateAndTheOccupancyRate` |
| CP-S2-W-13 | HU-34, alternative flow | View the dashboard when there are no rooms; occupancy is zero | **Passed:** `dashboardUsesZeroOccupancyWhenThereAreNoRooms` |
| CP-19 | HU-18 / CA-02 / #59 | Attempt to take a room with an active booking out of service, then retrieve the booking | **Passed locally:** see QA-E01 through QA-E03 |

Test location: the room details, cancellation, and role methods are in `Sprint2IntegrationTest`; the task and dashboard methods are in `StaffSprint2IntegrationTest`.

### 2.1. Bug #59 Background

In Sprint 1, test case CP-19 identified an inconsistency: an administrator could mark a room as unavailable while the guest’s booking remained confirmed. The original failed result is preserved on the Sprint 1 page.

The base version for this Sprint already included the fix. In Sprint 2, we verified it and added 64 local regression scenarios.

**HU-18 / CA-02:** given a room with an active booking, an attempt to make it unavailable must prevent an inconsistent state or clearly handle the affected booking. The implemented solution rejects the room status change.

### 2.2. Current CP-19 Evidence

#### QA-E01 – Maintenance Attempt Rejected

**Preconditions:** room QA59 is available and has a confirmed booking from October 20 to October 22, 2026.  
**Action:** the administrator attempts to change the room’s status to Maintenance.  
**Result:** HTTP 409; QA59 remains Available.

<p align="center"><img src="https://github.com/user-attachments/assets/f509f9d2-688e-4072-9dab-964eb62aeb7f" alt="QA-E01 - CP-19 - Maintenance attempt rejected" width="900"></p>

#### QA-E02 – Out-of-Service Attempt Rejected

**Action:** the administrator attempts to change the same room’s status to Out of Service.  
**Result:** HTTP 409; the previous status is preserved. The identical final status visible in both screenshots corresponds to two separate rejected attempts.

<p align="center"><img src="https://github.com/user-attachments/assets/21618172-f9a2-4fef-9bc3-9b1c6cb2725c" alt="QA-E02 - CP-19 - Out-of-service attempt rejected" width="900"></p>

#### QA-E03 – Guest Booking Preserved

**Action:** after the two rejected attempts, the guest opens My Bookings.  
**Result:** the booking remains confirmed and is consistent with a room that has not been taken out of service.

<p align="center"><img src="https://github.com/user-attachments/assets/4b0d7c17-939a-46f5-9bdb-d854e6e5008e" alt="QA-E03 - CP-19 - Booking preserved" width="900"></p>

Message displayed by the interface:

> The room has active bookings. Reassign or cancel the bookings before taking it out of service.

### 2.3. CP-19 Execution Summary

| Verification | HTTP response | Final room status | Final booking status | Result |
|---|---|---|---|---|
| Attempt to change to MAINTENANCE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| Attempt to change to OUT_OF_SERVICE | 409 | AVAILABLE | CONFIRMED | **Passed** |
| My Bookings query | Successful query | AVAILABLE (verified through the API) | CONFIRMED | **Passed** |

The test data was prepared through the API in an isolated local database, and the interface flow was executed with Playwright.

---

## 3. Automated Software Tests

### 3.1. Strategy

| Functionality | Test type | Rationale |
|---|---|---|
| HU-06: details and availability | Parameterized integration | Verifies the API, room data, calculations, and operational statuses |
| HU-11: cancellation and deadline | Integration and unit tests | Verifies persistence and refunds, as well as time boundaries using a fixed clock |
| HU-24: roles and sessions | Integration | Verifies actual server permissions and session revocation |
| HU-25 through HU-28: task workflow | Integration | Verifies assignment, ownership, and transitions using persisted data |
| HU-34: occupancy | Integration | Checks statuses and calculations, including an empty inventory |
| HU-18 / #59 | Integration, parameterized, and concurrency tests | Verifies both endpoints, statuses, periods, isolation, and simultaneous conflicts |
| CP-19 interface flow | E2E with Playwright | Verifies the visible message and the guest’s subsequent query |

Authorization is validated on the server through calls to `requireUser`. No performance tests are used in this Sprint.

### 3.2. Happy Path and Alternative Flow by Functionality

HU-06, HU-11, HU-24, HU-25, and HU-34 have separate methods for the happy path and the alternative flow.

HU-26, HU-27, and HU-28 verify both types of scenarios within a single method per story. **Pending:** split them into independent tests—one happy-path test and one alternative-flow test per story—then execute and document them.

### 3.3. Local Execution Results

| Suite | Invocations | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| Sprint1IntegrationTest | 37 | 0 | 0 | 0 |
| Sprint2IntegrationTest | 33 | 0 | 0 | 0 |
| StaffSprint2IntegrationTest | 7 | 0 | 0 | 0 |
| CancellationPolicyTest | 4 | 0 | 0 | 0 |
| HotelStoriesIntegrationTest | 2 | 0 | 0 | 0 |
| Bug59RegressionTest (local extension) | 64 | 0 | 0 | 0 |
| **Local total** | **147** | **0** | **0** | **0** |

The 147 invocations consist of **83** from suites already in `main`, plus **64** new Bug #59 scenarios that currently exist only locally. These are neither manual tests nor a CI execution with the extension integrated.

### 3.4. Bug #59 Regression Coverage

| Group | Scenarios | Result |
|---|---:|---|
| Active bookings: 2 endpoints, 2 target statuses, 2 booking statuses, and 3 periods | 24 | 24 passed |
| Nonconflicting conditions: 2 endpoints, 2 target statuses, and 7 conditions | 28 | 28 passed |
| Active booking for another room | 4 | 4 passed |
| One active booking among inactive bookings | 4 | 4 passed |
| Concurrent booking creation and status change | 4 | 4 passed |
| **Total** | **64** | **64 passed** |

The seven nonconflicting conditions are:

1. No bookings.
2. Cancelled future booking.
3. Completed future booking.
4. Confirmed booking in the past.
5. Confirmed booking with check-out today.
6. Checked-in booking with past dates.
7. Checked-in booking with check-out today.

The tests use a fixed clock set to June 10, 2030; this is a synthetic date. A check-out on the current date does not block the change because the rule checks `check-out > today`.

### 3.5. Execution Evidence and Limitations

The Surefire XML files, Maven logs, and frontend logs make up the evidence package.

| Evidence | Contents |
|---|---|
| QA-E01 / QA-E02 / QA-E03 | CP-19 screenshots |
| CP19-navegador.json | HTTP responses and final room and booking statuses |
| TEST-co.lindomar.Bug59RegressionTest.xml | Results of the 64 new scenarios |
| Other TEST-*.xml files | Results of the 83 existing invocations |
| backend-verify.log | Maven execution, tests, Spotless, and Checkstyle |
| frontend-lint.log | ESLint and Prettier |
| frontend-build.log | Frontend build |

Passed local checks: `mvn verify`, Spotless, Checkstyle, `npm run lint`, and `npm run build`.

**Known limitations:**

- H2 in PostgreSQL mode is not equivalent to running against an actual PostgreSQL database.
- The coverage percentage is not yet measured.
- The four concurrency scenarios do not constitute a stress test.

### 3.6. CI, Quality, and Extras

The [version-controlled workflow](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/.github/workflows/ci.yml) runs backend checks, frontend checks, and Docker image builds on PRs targeting `main`. In the [reviewed execution](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/38580167558), all three jobs completed successfully.

| Extra | Status |
|---|---|
| Static analysis | Configured; local execution passed |
| Tests on every PR | Configured for PRs targeting `main` |
| Blocking merges when tests fail | **Pending verification:** review branch protection / rulesets and permissions |
| JaCoCo | **Pending:** the workflow uploads an artifact, but `pom.xml` does not configure the plugin |
| Coverage | **Pending:** no percentage or threshold defined |

### 3.7. How to Reproduce the Tests

From `backend`, with Java 21 and Maven:

```bash
mvn --batch-mode --no-transfer-progress verify
```

To run the local Bug #59 suite after adding `Bug59RegressionTest.java` to `backend/src/test/java/co/lindomar/`:

```bash
mvn --batch-mode --no-transfer-progress -Dtest=Bug59RegressionTest test
```

From `frontend`:

```bash
npm ci
npm run lint
npm run build
```

---

## 4. Usability Testing Protocol

In this Sprint, we planned the tests; they will be executed in Sprint 3. No participants have been recruited, and no results are available yet.

### 4.1. Objective

Evaluate whether guests, employees, and administrators:

- Understand the navigation.
- Complete their main tasks.
- Interpret booking, room, and task statuses.
- Understand validation and conflict messages.

### 4.2. Format and Participants

**Format:** moderated sessions, either in person or remotely, using the same application version and equivalent test data. **Duration:** 20 to 30 minutes per session.

| Profile | Participants |
|---|---:|
| Guests | 5 |
| Employees | 5 |
| Administrators | 5 |
| **Total** | **15** |

Participants must have experience representative of their role. The sample is exploratory, not statistically representative.

**To be defined:** recruitment, session dates, moderator, observer, location or platform, and recording arrangements.

### 4.3. Tasks, Hypotheses, Questions, and Criteria

The thresholds are targets we propose for Sprint 3.

| ID / Profile | Hypothesis | Participant task | Research question | Evaluation criterion |
|---|---|---|---|---|
| U01 / guest | Viewing room details beforehand helps users decide and complete a booking | Find a room for the given dates and requirements, review what it offers, and book it | Are the features, availability, and total price understood before confirmation? | 5 out of 5 complete without assistance; within 3 minutes |
| U02 / guest | A visible policy helps users understand whether cancellation is possible | Your plans have changed: review your upcoming booking and determine whether you can cancel it; do so if possible | Are the deadline and final status understood? | At least 4 out of 5 complete the task and explain the result; within 2 minutes |
| U03 / employee | A list of employees’ own tasks makes them easier to find and update | Find the activity you need to perform, report that you have started it, and record its completion | Can users distinguish between pending, in-progress, and completed statuses? | At least 4 out of 5 complete without assistance; find the task in no more than 3 clicks, excluding login |
| U04 / administrator | The task form allows responsibilities to be assigned without confusion | Assign an inspection to an employee for a given date | Are the assignee, deadline, and assignment result understood? | At least 4 out of 5 save the task with correct data; within 3 minutes |
| U05 / administrator | The indicators distinguish occupancy from operational restrictions | Describe how many rooms are occupied and which cannot be offered | Can users distinguish between occupied, reserved, and out-of-service statuses? | At least 4 out of 5 interpret them correctly; within 1 minute |
| U06 / administrator | The message for #59 explains the restriction without prompting an incorrect action | You need to take a room with an active booking out of service: attempt the change and explain what happened | Are the reason for rejection and what needs to be reviewed understood? | At least 4 out of 5 explain the conflict; no inconsistent changes |

With five guests, meeting a 90% target for U01 requires 5 successes out of 5; 4 out of 5 cannot be rounded up to 90%. Whenever possible, task order within each profile will be alternated to reduce the learning effect.

### 4.4. Session Script

1. Explain the purpose: the system is being evaluated, not the participant.
2. Obtain informed consent to participate and separate consent to record.
3. Use synthetic accounts and data.
4. Ask about previous experience with bookings or the tasks associated with the role.
5. Read each scenario without naming buttons or guiding the solution.
6. Start the timer.
7. Record actions, errors, and questions.
8. Note any assistance and classify the result as assisted.
9. After each task, ask:
   - “What did you expect to happen?”
   - “What were you unsure about?”
   - “How do you interpret this result?”
10. Collect a perceived-ease rating on a scale from 1 to 5 and one suggestion for improvement.
11. Close the session, thank the participant, and record observations without unnecessary personal data.

The 1-to-5 ease scale is custom; it is not the SUS scale.

### 4.5. Metrics

```text
Unassisted success rate = tasks completed correctly without assistance / valid attempts × 100
```

The following will also be recorded:

- Time per task.
- Defined navigation clicks.
- Errors.
- Assistance received.
- Understanding of statuses.
- Perceived ease.

Each attempt is classified as *not completed*, *completed with assistance*, or *completed without assistance*. Failures will not be excluded to improve the success rate.

### 4.6. Data Collection Template

| Participant (anonymous) | Profile | Task | Result | Time | Clicks | Errors / Assistance | Understanding | Ease 1–5 | Observations |
|---|---|---|---|---|---|---|---|---|---|
| _To be completed in Sprint 3_ | | | | | | | | | |

### 4.7. Planned Analysis

1. Analyze results by profile and task.
2. Compare them against the proposed criteria.
3. Classify each hypothesis as confirmed, not confirmed, or inconclusive.
4. Prioritize findings by impact and frequency.
5. Propose changes linked to the observations.
6. Record the limitations of the sample and session conditions.

---

## 5. Appendix: Bug #59 Regression Scenarios

These scenarios belong to the local `Bug59RegressionTest` extension.

**Conventions**

- **M:** MAINTENANCE. **FS:** OUT_OF_SERVICE.
- **d±n:** days relative to June 10, 2030.
- **409:** room status change rejected due to a conflict.
- **200:** change accepted and persisted.
- **200/409:** exactly one of the two concurrent operations succeeds, and the other is rejected.

The 24 cases involving an active booking verify HTTP 409, unchanged room data, unchanged booking status, and booking visibility for its guest. Accepted changes verify HTTP 200 and persistence of the target status. Concurrent cases verify that the booking and the incompatible status change cannot both succeed.

<details>
<summary>View the 64 executed scenarios</summary>

| Case | Method | Target | Booking status and period / condition | Expected and verified HTTP | Result |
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
| CP-S2-59-025 | PATCH | M | No bookings | 200 | **Passed** |
| CP-S2-59-026 | PATCH | M | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-027 | PATCH | M | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-028 | PATCH | M | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-029 | PATCH | M | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-030 | PATCH | M | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-031 | PATCH | M | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-032 | PATCH | FS | No bookings | 200 | **Passed** |
| CP-S2-59-033 | PATCH | FS | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-034 | PATCH | FS | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-035 | PATCH | FS | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-036 | PATCH | FS | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-037 | PATCH | FS | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-038 | PATCH | FS | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-039 | PUT | M | No bookings | 200 | **Passed** |
| CP-S2-59-040 | PUT | M | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-041 | PUT | M | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-042 | PUT | M | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-043 | PUT | M | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-044 | PUT | M | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-045 | PUT | M | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-046 | PUT | FS | No bookings | 200 | **Passed** |
| CP-S2-59-047 | PUT | FS | CANCELLED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-048 | PUT | FS | COMPLETED; d+5 to d+7 | 200 | **Passed** |
| CP-S2-59-049 | PUT | FS | CONFIRMED; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-050 | PUT | FS | CONFIRMED; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-051 | PUT | FS | CHECKED_IN; d-4 to d-2 | 200 | **Passed** |
| CP-S2-59-052 | PUT | FS | CHECKED_IN; d-2 to d+0 | 200 | **Passed** |
| CP-S2-59-053 | PATCH | M | Future CONFIRMED booking for another room | 200 | **Passed** |
| CP-S2-59-054 | PATCH | FS | Future CONFIRMED booking for another room | 200 | **Passed** |
| CP-S2-59-055 | PUT | M | Future CONFIRMED booking for another room | 200 | **Passed** |
| CP-S2-59-056 | PUT | FS | Future CONFIRMED booking for another room | 200 | **Passed** |
| CP-S2-59-057 | PATCH | M | CANCELLED + COMPLETED + CONFIRMED; only one active future booking | 409 | **Passed** |
| CP-S2-59-058 | PATCH | FS | CANCELLED + COMPLETED + CONFIRMED; only one active future booking | 409 | **Passed** |
| CP-S2-59-059 | PUT | M | CANCELLED + COMPLETED + CONFIRMED; only one active future booking | 409 | **Passed** |
| CP-S2-59-060 | PUT | FS | CANCELLED + COMPLETED + CONFIRMED; only one active future booking | 409 | **Passed** |
| CP-S2-59-061 | PATCH | M | Concurrent creation of a future booking | 200/409 | **Passed** |
| CP-S2-59-062 | PATCH | FS | Concurrent creation of a future booking | 200/409 | **Passed** |
| CP-S2-59-063 | PUT | M | Concurrent creation of a future booking | 200/409 | **Passed** |
| CP-S2-59-064 | PUT | FS | Concurrent creation of a future booking | 200/409 | **Passed** |

</details>