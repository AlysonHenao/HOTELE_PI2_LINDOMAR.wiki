# Automated Software Testing Strategy

### Automated Testing Matrix

| Functionality / Component | Test Type | Justification & Coverage Strategy |
|---|---|---|
| **Authentication & RBAC (HU-02, HU-24)** | Unit & Integration | Verify that security filters correctly authenticate valid credentials, reject unauthorized attempts, and enforce server-side role permissions (`@PreAuthorize`). |
| **Room Search & Availability (HU-04, HU-08)** | Integration / Repository | Ensure availability queries accurately handle date range overlaps and prevent double-booking conflicts on the backend. |
| **Reservation Lifecycle (HU-08, HU-11)** | E2E / Integration | Validate the complete lifecycle flow from room selection and booking creation to cancellation and inventory release. |
| **Task Management Workflow (HU-25 to HU-28)** | Integration | Test the transactional flow of task assignment by administrators and subsequent status updates by employees. |
| **System Performance & Endpoints** | Performance / Smoke | Lightweight automated smoke checks verifying that core API endpoints respond within acceptable thresholds ($< 500$ ms). |

### Quality Gates and Code Coverage
- **JaCoCo Integration:** Configured in the Maven build lifecycle to enforce code coverage measurements.
- **Rule Enforcement:** Automated test suites run on every Pull Request via GitHub Actions (**TT-03**). Merges are blocked if tests fail or if code quality violations are detected by Checkstyle (**TT-04**) or ESLint.


# Usability Testing Protocol

### 1. Objectives of the Usability Evaluation
- Evaluate whether end-users (guests, hotel employees, and administrators) can efficiently complete core tasks without excessive friction.
- Measure user satisfaction, task completion rates, error frequency, and time-on-task across the primary portal workflows.

### 2. User Tasks for Evaluation
1. **Guest Task:** Register a new account, search for a pet-friendly room for a specific weekend, complete a reservation, and verify it under "My Reservations".
2. **Employee Task:** Log in, review the assigned maintenance tasks inbox, update a task status from *Pending* to *In Progress*, and finally mark it as *Completed*.
3. **Administrator Task:** Log into the administrative dashboard, review current hotel occupancy metrics, create a new maintenance task, and assign it to an employee.

### 3. Hypotheses and Research Questions
- *Hypothesis 1:* The streamlined room search and booking wizard will allow a guest to complete a reservation in under 3 minutes with a task success rate greater than $90\%$.
- *Hypothesis 2:* Role-based dashboards successfully reduce cognitive load, allowing employees to locate and update their assigned tasks in fewer than 3 clicks.
- *Research Questions:* 
  - Are the interface labels and navigational cues clear to users without technical backgrounds?
  - Do users encounter ambiguity when checking room availability against existing reservations?

### 4. Evaluation Metrics (Measurable Criteria)
- **Task Success Rate:** Percentage of users who successfully complete the assigned goal without critical errors.
- **Time on Task:** Duration (in seconds/minutes) required to finish each scenario.
- **Error Count:** Number of user mistakes or missteps made during execution.
- **System Usability Scale (SUS) / Satisfaction:** Post-test qualitative survey score measuring perceived ease of use.


# Test Case Report and Bug #59 Verification

## 1. Execution Information

| Item | Description |
|---|---|
| Application evaluated | Hotel Lindomar |
| Execution date | October 14, 2026 |
| Time zone | America/Bogota |
| Base version | f88be968e19c117b477337edee507d394b94fc8f |
| Environment | Local, using an in-memory H2 database in PostgreSQL mode |
| Backend | Java 21, Maven 3.9.9, and Spring Boot 3.3.2 |
| Automated tests | JUnit 5, Spring Boot, and MockMvc |
| Interface tests | Google Chrome through Playwright, with a local frontend and API |
| Evidence | Screenshots, HTTP responses, Surefire XML results, and execution logs |
| Scope | Bug #59 verification and reporting of tests executed for Sprint 2 |

> **Result convention:** **Passed** indicates that the checks met the expected result. **Failed** indicates a verified discrepancy. **Not executed** is used when sufficient evidence is unavailable. The tests described here are automated; the screenshots do not represent usability sessions with participants.

---

## 2. Bug #59 Follow-up

### Description of the Sprint 1 Finding

During the execution of **CP-19**, associated with **HU-18 / CA-02**, it was identified that an administrator could change a room with an active reservation to **Maintenance** or another unavailable status. The guest's reservation continued to appear as **Confirmed**, creating an inconsistency.

- **User story:** HU-18 - Update Room Status.
- **Acceptance criterion:** CA-02.
- **Original test case:** CP-19.
- **Defect:** [Bug #59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59).
- **Background:** [Sprint 1 Tests](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Sprint-1).

### Existing Fix Verified in Sprint 2

The base version already contained validation that prevents changing a room to `MAINTENANCE` or `OUT_OF_SERVICE` when it has a `CONFIRMED` or `CHECKED_IN` reservation whose check-out date is later than the current date.

When this conflict occurs, the system returns **HTTP 409**, preserves the room's previous status, and leaves the reservation unchanged. The same rule applies to both endpoints:

- `PATCH /api/rooms/{id}/status`: room status update.
- `PUT /api/rooms/{id}`: room editing.

The reservation can remain confirmed because the change that would remove the room from service was rejected. This is the prevention alternative allowed by CA-02.

**Contribution of this review:** verification of the existing fix, addition of 64 automated regression scenarios, and collection of current browser workflow evidence. The original implementation of the fix is not attributed to this review.

---

## 3. Functional Test Case Design and Execution

### HU-18: Update Room Status

**CA-01:** Given an existing room, when the administrator changes its status, the system stores the new status and reflects it correctly in the room inventory and availability.

**CA-02:** Given a room with an active reservation, when the administrator attempts to change the room to a status that makes it unavailable, the system must prevent an inconsistent state or clearly handle the affected reservation. An active reservation must not remain unchanged and confirmed while the associated room is marked as unavailable.

These criteria are retained from the Sprint 1 Wiki. CP-19 retains its original identifier. The identifiers `CP-S2-59-*` distinguish new regression scenarios without replacing the historical test cases.

### CP-19 - Verification 1: Change to Maintenance

**Preconditions:**

- Test room QA59 is available.
- The guest has a confirmed reservation for October 20–22, 2026.
- The administrator is authenticated.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-19 / verification 1 | CA-02 | Log in as administrator → open Rooms → locate QA59 → select Maintenance | Reject the conflicting change, explain the reason, and preserve the previous status | The request returned HTTP 409; the active reservations message appeared, and QA59 remained Available | **Passed** |

#### Evidence E01 - Change to Maintenance Rejected

The system displayed the following message in Spanish:

**“La habitación tiene reservas activas. Reubica o cancela las reservas antes de retirarla del servicio”**

English translation: **“The room has active reservations. Relocate or cancel the reservations before removing it from service.”**

The QA59 row retained the **Available** status.

<p align="center"><img src="https://github.com/user-attachments/assets/f509f9d2-688e-4072-9dab-964eb62aeb7f" alt="E01 - CP-19 - Change to Maintenance rejected; QA59 remains Available" width="900"></p>

---

### CP-19 - Verification 2: Change to Out of Service

**Preconditions:** the same room, QA59, retains its confirmed reservation and Available status after the first rejected attempt.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-19 / verification 2 | CA-02 | Keep the administrator session active → locate QA59 → select Out of Service | Apply the same protection and preserve consistency between the room and its reservation | The request returned HTTP 409; the conflict message appeared, and QA59 remained Available | **Passed** |

#### Evidence E02 - Change to Out of Service Rejected

The second screenshot again shows the conflict message and QA59 as available.

Both administrator screenshots show the same final status because neither change was accepted. The execution record distinguishes the requested target statuses: `MAINTENANCE` and `OUT_OF_SERVICE`.

<p align="center"><img src="https://github.com/user-attachments/assets/21618172-f9a2-4fef-9bc3-9b1c6cb2725c" alt="E02 - CP-19 - Change to Out of Service rejected; QA59 remains Available" width="900"></p>

---

### CP-19 - Verification 3: View the Guest's Reservation

**Preconditions:** both administrator attempts were rejected, and the guest's reservation for QA59 remains unchanged.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-19 / verification 3 | CA-02 | Log out of the administrator session → log in as the reservation owner → open My Reservations → review QA59 → verify the status through the API | Preserve a reservation consistent with the room that could not be removed from service | My Reservations displayed QA59 as Confirmed; the API confirmed room status AVAILABLE and reservation status CONFIRMED | **Passed** |

#### Evidence E03 - Reservation Remains Confirmed and Consistent After Rejection

The reservation for October 20–22, 2026 remained visible to its guest as **Confirmed**.

This is consistent because QA59 remained operationally available. Its dates remain subject to reservation availability checks.

<p align="center"><img src="https://github.com/user-attachments/assets/4b0d7c17-939a-46f5-9bdb-d854e6e5008e" alt="E03 - CP-19 - My Reservations displays the confirmed QA59 reservation after the rejected changes" width="900"></p>

### Technical Record of the Visual Workflow

| Verification | HTTP Response | Final Room Status | Final Reservation Status |
|---|---|---|---|
| Attempt MAINTENANCE | 409 | AVAILABLE | CONFIRMED |
| Attempt OUT_OF_SERVICE | 409 | AVAILABLE | CONFIRMED |
| View My Reservations | Successful query | AVAILABLE, verified through the API | CONFIRMED |

Test data was prepared through the API in an isolated local database. Login, room status change attempts, and the guest's reservation view were then executed through the interface using Playwright.

Screenshots E01, E02, and E03 belong to this execution. Historical screenshots of the defect were not reused as evidence of the current result.

---

## 4. Automated Testing Strategy

| Functionality | Test Type | Justification |
|---|---|---|
| Room status change without active reservations | HTTP and persistence integration | Verifies the happy path: HTTP 200 and the new status persisted through both endpoints |
| Change to Maintenance or Out of Service with active reservations | HTTP, persistence, and guest query integration | Verifies the alternative flow: HTTP 409, preserved data, and reservation visibility for its owner |
| Reservation dates and statuses | Parameterized integration | Checks future, current, past, cancelled, and completed reservations, including check-out on the current date |
| One active reservation among several inactive reservations | Integration | Verifies that a single active reservation is sufficient to prevent the change |
| Reservation belonging to another room | Integration | Verifies that a room is not blocked by another room's reservations |
| Simultaneous reservation creation and removal from service | Concurrent integration | Checks that both incompatible operations cannot succeed simultaneously |
| Administrator workflow and My Reservations | Browser E2E | Complements HTTP tests with the visible message, preserved selection, and guest reservation view |
| Existing project functionality | Regression | Reruns existing suites to verify that their assertions continue to pass |

---

## 5. Automated Regression Cases for Bug #59

**64 scenarios** were added in `Bug59RegressionTest`.

### Common Preconditions and Procedure

1. Prepare an independent room and the reservations specified for each scenario.
2. Authenticate the administrator.
3. Request the change through PATCH or PUT using the specified target status.
4. Verify the HTTP response.
5. Query the persisted data to verify the final status.
6. In the 24 active reservation scenarios, also verify that the reservation remains visible through `/api/reservations/mine` using the reservation owner's session.

Each request executes its own transaction.

For active reservation scenarios, the room's initial status is `AVAILABLE` when the reservation is `CONFIRMED` and `OCCUPIED` when it is `CHECKED_IN`.

### Matrix Conventions

- **Fixed test date:** June 10, 2030, at 11:00, America/Bogota. This is reproducible synthetic test data; the actual execution took place on October 14, 2026.
- **Period:** relative check-in and check-out days. For example, `d+5 to d+7` means arrival five days after the fixed date and departure seven days after it.
- **M:** MAINTENANCE.
- **FS:** OUT_OF_SERVICE.
- **409:** the change is rejected and the room is preserved; active reservation cases also verify that the reservation remains unchanged.
- **200:** the change is accepted and the new status is persisted; any prepared reservation retains its status.
- **200/409:** when reservation creation races against the status change, one operation must succeed and the other must be rejected. Final consistency is verified.
- **Passed:** all assertions for the corresponding invocation were satisfied.

Cases involving old statuses or unusual dates are prepared synthetically to test the rule; they do not represent actual observed stays.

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

### Summary of the 64 Scenarios

| Group | Count | Result |
|---|---:|---|
| Active reservations: two endpoints, two targets, two statuses, and three periods | 24 | **24 passed** |
| Non-conflicting conditions: two endpoints, two targets, and seven conditions | 28 | **28 passed** |
| Active reservation belonging to another room | 4 | **4 passed** |
| One active reservation among several inactive reservations | 4 | **4 passed** |
| Simultaneous reservation creation and room status change | 4 | **4 passed** |
| **Total** | **64** | **64 passed** |

The seven non-conflicting conditions are:

1. No reservation.
2. Cancelled future reservation.
3. Completed future reservation.
4. Confirmed past reservation.
5. Confirmed reservation with check-out today.
6. Checked-in reservation with past dates.
7. Checked-in reservation with check-out today.

Check-out on the current date does not block the change under the current rule, which compares `check-out > today`. This boundary describes the verified implementation; it is not presented as an additional instructor requirement.

---

## 6. Sprint 2 Test Execution Report

The complete backend test suite was executed, including the existing tests and the 64 new scenarios for Bug #59.

| Suite | Rerun Scope | Executed | Failures | Errors | Skipped |
|---|---|---:|---:|---:|---:|
| Bug59RegressionTest | Extended regression coverage for HU-18 / CP-19 | 64 | 0 | 0 | 0 |
| Sprint2IntegrationTest | Details and availability, cancellation, roles, automatic tasks, and reservation rules | 33 | 0 | 0 | 0 |
| StaffSprint2IntegrationTest | Task assignment and progress, viewing assigned tasks, and dashboard metrics | 7 | 0 | 0 | 0 |
| CancellationPolicyTest | Cancellation deadline boundary | 4 | 0 | 0 | 0 |
| Sprint1IntegrationTest | Regression for registration, search, editing, statuses, and permissions | 37 | 0 | 0 | 0 |
| HotelStoriesIntegrationTest | Session; reservation workflow, viewing, and photographic evidence | 2 | 0 | 0 | 0 |
| **Total** | | **147** | **0** | **0** | **0** |

**Result:** all **147 automated test invocations passed**.

The total includes parameterized invocations: it does not represent 147 user stories or 147 manual tests. Of the 147 invocations, 83 belong to existing suites that were rerun, and 64 belong to the new Bug #59 suite.

### Quality Checks Executed

| Check | Actual Result |
|---|---|
| Maven verify | BUILD SUCCESS |
| Backend tests | 147 executed; 0 failures; 0 errors; 0 skipped |
| Spotless | Formatting verification passed |
| Checkstyle | 0 violations |
| ESLint and Prettier | Verification passed through npm run lint |
| Frontend build | Passed through npm run build |
| CP-19 browser workflow | Both target statuses rejected; room and reservation remained consistent |

### Execution Evidence Register

| Evidence | Content |
|---|---|
| E01 | Screenshot of the rejected Maintenance attempt |
| E02 | Screenshot of the rejected Out of Service attempt |
| E03 | Screenshot of the guest's reservation after both rejected attempts |
| CP19-navegador.json | Record of both HTTP 409 responses and final AVAILABLE / CONFIRMED statuses |
| TEST-co.lindomar.Bug59RegressionTest.xml | Original results for the 64 new scenarios |
| TEST-*.xml files for the other suites | Original results for the 83 existing test invocations that were rerun |
| backend-verify.log | Complete Maven verify execution log, tests, and backend checks |
| frontend-lint.log and frontend-build.log | Frontend check and build logs |

The original technical files were retained in the evidence package for this execution. Images E01, E02, and E03 are linked directly in this report.

---

## 7. Defect Status and Comparison Between Sprints

| Item | Sprint 1 | Sprint 2 Rerun |
|---|---|---|
| CP-19 | **Failed:** the room status change was accepted while the reservation remained confirmed | **Passed in the tested environment:** conflicting changes are rejected |
| Room with an active reservation | Could become unavailable | Retains its previous status when the verified conflict exists |
| Guest's reservation | Remained confirmed despite the room being removed from service | Remains confirmed and consistent with a room that was not removed from service |
| Evidence | Historical screenshots of the Sprint 1 finding | Screenshots E01, E02, E03, and results from this execution |

**Bug #59 conclusion:** the inconsistency was not reproduced in the verified scenarios. The existing fix behaved according to the prevention alternative described in HU-18/CA-02.

The historical failed result from Sprint 1 is preserved, and this Sprint 2 rerun is recorded separately.

---

## 8. Reproduction and Verification Limits

### Running the Tests

From the `backend` directory, with Java 21 and Maven:

    mvn --batch-mode --no-transfer-progress verify

To run only the new suite, with `Bug59RegressionTest.java` added to `backend/src/test/java/co/lindomar/`:

    mvn --batch-mode --no-transfer-progress -Dtest=Bug59RegressionTest test

From the `frontend` directory:

    npm ci
    npm run lint
    npm run build
