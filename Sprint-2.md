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