# Product Definition

## Section 1. Project Overview

### Problem Description and Software Solution
#### Problem Description

Hotel Lindomar currently lacks an integrated platform to manage reservations, room availability, and internal hotel operations. Most of these processes rely on manual procedures or disconnected tools, which makes it difficult to keep information up to date and increases the likelihood of operational errors.
Guests have no online platform where they can easily browse available rooms, compare features, or complete bookings based on their preferences. Administrators need a centralized system to oversee hotel operations, while employees require a structured way to receive and manage daily tasks such as maintenance requests.
These limitations affect both customer satisfaction and operational efficiency, increasing response times, reducing the accuracy of information, and hindering communication among staff.

#### Software Solution
The proposed solution is the **Lindomar Hotel Management System**, a web application that centralizes reservation management and hotel operations on a single platform, with a secure and intuitive environment where each user interacts according to their role through a **Role-Based Access Control (RBAC)** model.

Three roles are defined:

- **Guest:** registers, logs in, browses available rooms, and books according to their preferences, filtering by type, balcony, pet-friendly option, capacity, price, and additional services. Can review, modify, or cancel their reservations when allowed.
- **Administrator:** manages the hotel's daily operations from a dedicated dashboard: room availability, reservations, room information, maintenance task assignment, occupancy, and employee accounts/permissions.
- **Employee:** access limited to operational functionality: receives notifications, reviews assigned maintenance or repair tasks, updates progress, and reports upon completion.

#### Role-Based Access Control

To ensure information security and proper system management, the application will implement a Role-Based Access Control (RBAC) model.

- *Guests* will only have access to their personal profile and reservation-related functionalities.
- *Employees* will access operational tasks and maintenance requests assigned by administrators.
- *Administrators* will have complete access to hotel management features, including reservations, room management, employee administration, maintenance requests, and system monitoring.

This permission structure ensures secure access to information, prevents unauthorized actions, and improves the organization's daily workflow.

---

### Project Members and Roles
| Team Member | Primary Role | Secondary Role | Responsibilities | Email |
|-------------|--------------|----------------|------------------|-----|
| Alyson Henao | Scrum Master | Software Architect (when required) | Lead the Scrum methodology, plan and facilitate team meetings, remove impediments, monitor the project's progress, and support the definition of the system architecture when necessary. | adhenaof@eafit.edu.co |
| Emily Cardona | UX/UI Designer | Tester | Design the user experience and interface, create prototypes, validate the platform's usability, and participate in functional testing to ensure the application meets the established requirements. | ecardonac2@eafit.edu.co |
| Julián Jiménez | Software Developer | — | Implement the system's functionalities, develop both the frontend and backend according to the project plan, fix bugs, and participate in the integration of the software components. | jjimenezg3@eafit.edu.co |
| José Luis Restrepo | Software Developer | Software Architect (when required) | Develop the system's functionalities and collaborate on the software architecture design by defining the technical structure, technologies, and development best practices. | jlrestrepot@eafit.edu.co |
| Fabiola Valencia | UX/UI Designer | Tester | Design intuitive, user-centered interfaces, create prototypes, validate the user experience, and perform functionality and usability testing to ensure the quality of the final product. | fvalenciab@eafit.edu.co |

---

### Target Audience and Context

```mermaid
flowchart TB

subgraph Users
    G["Guest"]
    A["Administrator"]
    E["Employee"]
end

subgraph System
    HMS["Lindomar Hotel Management System"]
end

subgraph External_Services
    AUTH["Authentication Service"]
    NOTIF["Notification Service"]
end

G -->|Browse Rooms<br/>Book Reservations| HMS
A -->|Manage Hotel Operations| HMS
E -->|Manage Assigned Tasks| HMS

HMS --> AUTH
HMS --> NOTIF
```

### Interaction Process Description

The Lindomar Hotel Management System is designed for three types of users: Guests, Administrators, and Employees. Each user interacts with the system according to the permissions assigned through the Role-Based Access Control (RBAC) model.

## Guest Interaction

1. Accesses the hotel website.
2. If they don't have an account, they register; if they already have one, they log in.
3. The system authenticates them and enables guest functionality.
4. Browses the available rooms.
5. Filters by type, price, capacity, balcony, pets, and additional services.
6. Selects a room and proceeds with the reservation.
7. The system checks availability for the selected dates.
8. If available, the reservation is confirmed and saved.
9. Can review, modify, or cancel reservations when the hotel's policies allow it.

## Administrator Interaction

1. Logs in.
2. The system authenticates them and displays the administrative dashboard.
3. Manages room information (create, update, delete, change availability).
4. Manages guest reservations.
5. Assigns maintenance or repair tasks to employees.
6. Monitors hotel occupancy and operations.
7. Manages employee accounts and permissions.
8. The system saves the changes and notifies employees when a new task is assigned.

## Employee Interaction

1. Logs in.
2. The system authenticates them and displays their assigned tasks.
3. Reviews maintenance or repair requests.
4. Updates the status of each task (Pending, In Progress, or Completed).
5. The system records the progress and notifies the administrator.

---

#### Employee Interaction

1. The employee logs into the system.
2. The system authenticates the employee and displays the assigned tasks.
3. The employee reviews maintenance or repair requests.
4. The employee updates the status of each task (Pending, In Progress, or Completed).
5. The system records the progress and notifies the administrator of any updates.

---

## Glossary of Terms

| Term | Definition |
|------|------------|
| **RBAC (Role-Based Access Control)** | A security model that restricts system access based on the user's assigned role. |
| **Guest** | A user who accesses the platform to browse rooms and make reservations. |
| **Administrator** | A user responsible for managing hotel operations, including rooms, reservations, employees, and maintenance tasks. |
| **Employee** | A user responsible for completing operational and maintenance tasks assigned by administrators. |
| **Reservation** | A booking made by a guest for a specific room during a selected period. |
| **Room Availability** | The current status indicating whether a room can be reserved for a given period. |
| **Room** | A hotel accommodation that can be reserved by guests. Each room has attributes such as capacity, price, and available amenities. |
| **Maintenance Task** | A repair or maintenance activity assigned by an administrator to an employee. |
| **Dashboard** | The administrative interface used to monitor and manage hotel operations. |
| **Authentication** | The process of verifying a user's identity before granting access to the system. |
| **Authorization** | The process of determining which actions a user is allowed to perform based on their assigned role. |
| **Occupancy** | The current status of hotel rooms, such as occupied, available, or reserved. |
| **Notification** | A system-generated message informing users about task assignments, updates, or reservation changes. |
| **Room Filters** | Search options that allow guests to find rooms based on their preferences, such as price, capacity, or amenities. |
| **User Account** | A personal profile containing the user's information and login credentials. |


## Section 2. Needs Assessment

### Functional Requirements

The functional requirements for the *Lindomar Hotel Management System* were elicited during a team meeting held on *Monday, August 3. All project members participated in the session, along with the **Product Owner* during the first part of the meeting.

The team used *discussion and collaborative analysis* as the primary elicitation technique to identify the system's functional requirements, clarify business needs, and define the priority of each requirement. Through open conversation and debate, the team evaluated the expected value of each feature and reached a consensus on its importance for the Minimum Viable Product (MVP).

Once the requirements had been identified and prioritized, the development effort for each user story was estimated using the *Planning Poker* technique. This agile estimation method allowed all team members to participate actively in the estimation process, discuss different perspectives, and agree on a common effort value for each requirement.

<img height="800" src="https://github.com/user-attachments/assets/99d4ae16-dada-4e77-b97f-8cf75a67e9fe"/>
<img height="800" alt="WhatsApp Image 2026-08-05 at 12 23 31 (2)" src="https://github.com/user-attachments/assets/4b96d45a-d032-40f6-aeec-a094edfeac59" />


### Competitive Analysis

| Application | Company | Cost | How Lindomar Differs |
|-------------|----------|------|----------------------|
| **Cloudbeds** | Cloudbeds Inc. | Custom pricing (quote-based, typically starting around USD $100/month depending on hotel size). | Cloudbeds is a complete commercial hotel management platform focused on hotels of all sizes. Lindomar is specifically designed for small and medium-sized hotels, offering a simpler interface, lower operational complexity, integrated employee task management, and a lightweight architecture that can be self-hosted at a lower cost. |
| **Little Hotelier** | SiteMinder | Starts at approximately USD $109/month. | Little Hotelier focuses on reservations, channel management, and front desk operations. Lindomar extends these features by integrating maintenance task assignments, employee notifications, and role-based internal operations within a single platform developed specifically for the hotel's workflow. |
| **HotelRunner** | HotelRunner Inc. | Subscription plans with custom pricing based on hotel needs. | HotelRunner emphasizes online booking, distribution channels, and digital marketing. Lindomar focuses on operational management inside the hotel, combining reservation management, room administration, maintenance requests, employee task tracking, and role-based access control in one simplified system. |

### Competitive Advantage

Unlike commercial Property Management Systems (PMS), **Lindomar Hotel Management System** is specifically designed for small and medium-sized hotels that need an affordable, easy-to-maintain, and customizable solution.

The system integrates:

- Online room reservation with advanced room filters.
- Role-Based Access Control (RBAC).
- Room and availability management.
- Employee task assignment and maintenance request tracking.
- Reservation management for guests and administrators.
- Lightweight architecture based on Docker, Spring Boot, React, and PostgreSQL, allowing low deployment and maintenance costs.

This combination provides hotel owners with a centralized solution that covers both customer-facing services and internal hotel operations without requiring expensive enterprise software.

## Section 3. User Story Mapping and Product Backlog

### [Story Mapping](https://miro.com/app/board/uXjVH1ULqws=/?share_link_id=752436836137)

### [Product Backlog](https://github.com/users/AlysonHenao/projects/6/views/6?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C376550608%2C%22Linked+pull+requests%22%2C%22Sub-issues+progress%22%5D)

The functional requirements for the **Lindomar Hotel Management System** were elicited during a team meeting held on **Monday, August 3**. All project members participated in the session, along with the **Product Owner** during the first part of the meeting.

The team used **discussion and collaborative analysis** as the primary elicitation technique to identify the system's functional requirements, clarify business needs, and define the priority of each requirement. Through open conversation and debate, the team evaluated the expected value of each feature and reached a consensus on its importance for the Minimum Viable Product (MVP).

Once the requirements had been identified and prioritized, the development effort for each user story was estimated using the **Planning Poker** technique. This agile estimation method allowed all team members to participate actively in the estimation process, discuss different perspectives, and agree on a common effort value for each requirement.

### Sprint 1 Planning

# Sprint 1 Planning

## Sprint Details
| Field | Value |
|---|---|
| Sprint | Sprint 1 |
| Duration | 3 weeks |
| Start date | Monday, August 11, 2026 |
| End date | Sunday, August 31, 2026 |
| Tracking | Weekly 2 (11-08), Weekly 3 (18-08), Weekly 4 (25-08) |
| Sprint Review (with Product Owner) | Monday, September 1, 2026 |
| Sprint Retrospective | Monday, September 1, 2026, after the review |

## Sprint Goal
> By the end of Sprint 1, a guest can register, log in, search for an available room, and book it; and the administrator can maintain the room inventory and view all reservations. All business rules are validated on the server and verified with tests.

Note: most of this functionality already exists in the working prototype. Sprint 1 is not about building it from scratch — it is about **hardening** it: moving from "works in the demo" to "meets the acceptance criteria, validates on the server, and is tested."

## Committed Scope (sized in the GitHub Backlog, labeled `Sprint 1`)

| HU | Title | Size (GitHub label) | Points |
|---|---|---|---|
| HU-01 | Guest Registration | M | 3 |
| HU-02 | User Login | M | 3 |
| HU-04 | Search Available Rooms | S | 2 |
| HU-06 | View Room Details | S | 2 |
| HU-08 | Create Reservation | L | 5 |
| HU-16 | Create Room | M | 3 |
| HU-17 | Edit Room Information | S | 2 |
| HU-18 | Update Room Status | M | 3 |
| HU-20 | View Guest Reservations | M | 3 |

Point conversion used: S = 2, M = 3, L = 5 (GitHub only stores letter sizes; points are derived for capacity planning).

**Subtotal: 26 points**

## Technical Debt

| ID | Task | Points |
|---|---|---|
| TT-01 | Split `HotelController` into module-based controllers + service layer | 3 |
| TT-02 | Hash passwords with BCrypt | 2 |

**Subtotal: 5 points**

## Total Sprint Commitment: 31 points

## Pending Sizing — not yet part of the GitHub Sprint 1 backlog

The following user stories (finance module and cleaning staff recommendation) have **no S/M/L size label and are not tagged `Sprint 1`** in the GitHub backlog as of this planning. They must be sized and explicitly added to the sprint during Sprint Planning before they can be committed.

| HU | Title | Priority (GitHub label) | Size |
|---|---|---|---|
| HU-30 | Record Hotel Income | Should | Not sized |
| HU-31 | Record Hotel Expenses | Should | Not sized |
| HU-32 | View Financial Balance | Should | Not sized |
| HU-36 | Schedule Expense Reminders | Could | Not sized |
| HU-37 | Cleaning Staff Recommendation | Could | Not sized |

## Definition of Ready (DoR)
A story enters the sprint only if it has: written acceptance criteria, an estimated size (S/M/L), a MoSCoW priority, and an approved mockup if it touches the UI.

## Definition of Done (DoD)
A story is done when:
1. Code is on a `feature/HU-XX` branch, reviewed via Pull Request, and merged to `main`.
2. **All** acceptance criteria written in the issue are met.
3. Validation happens on the server, not only in the UI.
4. There is at least one automated test if business logic is involved.
5. It works on a clean `docker compose up --build`.
6. No unhandled errors in the browser console or backend exceptions.
7. The issue is closed, linked to its PR, and moved to "Done" on the board.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Monolithic files (`HotelController`, `main.jsx`) causing merge conflicts | High | TT-01 first, within the first 3 days |
| Plain-text passwords (HU-24 out of scope this sprint) | High | TT-02 covers hashing; server-side role enforcement moves to Sprint 2 |
| No automated tests today | Medium | DoD requires them starting this sprint |
| Finance/cleaning-staff stories not yet sized or scheduled | Medium | Size and confirm scope in Sprint Planning before committing |

## Tracking
Burndown chart over the committed points, updated at each weekly. Add **In Progress** and **In Review** columns to the "Lindomar Project" board — it currently only has Backlog and Done.

# Architectural Design

# Scope: MVP vs. Full Solution — LINDOMAR

## 1. What the current MVP is (PROTOTIPO_2)

A functional hotel management prototype with three roles (guest, employee,
administrator), built to **validate the business flow and user experience**,
not to run in production.

### 1.1 Features included in the MVP

| Module | MVP scope |
|---|---|
| **Authentication** | Login and guest registration. Plain-text passwords, no tokens, no session expiration. |
| **Guest** | Account registration, room search/filters, floor-by-floor availability map, create/cancel reservations, room service requests, FAQ assistant (keyword-based, not real AI). |
| **Employee** | Inbox of assigned tasks with status updates, inbox of guest requests to resolve. |
| **Administrator** | Room CRUD, reservation and request management, user management, task assignment, basic operational indicators, manual financial entries, scheduled expense reminders. |
| **Data** | PostgreSQL with seed data (`SeedData`), persisted via a Docker volume. |
| **Deployment** | `docker compose up` (frontend + backend + DB), no separate environments (dev/stage/prod). |

### 1.2 MVP Limitations: Evolution and Current Status (Updated at Sprint 3 Closure)

During Sprint 0, the initial MVP scope was defined with several technical and functional limitations to allow rapid prototyping. Over the course of Sprints 1, 2, and 3, the team actively tackled and resolved the most critical security, validation, and architectural debts.

The table below summarizes the original limitations, the sprint in which they were resolved, and the residual limitations that remain as future work for the full commercial product.

| Original MVP Limitation (Sprint 0) | Status at Sprint 3 | Resolution Details / Current Implementation |
|---|:---:|---|
| **Passwords in plain text** | **RESOLVED** | Implemented **BCrypt** hashing with salting ([HU-22](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/22)) in Sprint 1. Passwords are never stored or logged in plain text. |
| **No server-side permission enforcement (RBAC)** | **RESOLVED** | Implemented server-side role validation ([HU-24](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/24)) in Sprint 2. Protected endpoints verify the authenticated user's role (Guest, Employee, Administrator) on the backend. |
| **No session handling / Client-side only role** | **RESOLVED** | Backend session management implemented and secured in Sprint 1 and refined in Sprint 2 with dedicated role contexts and protected routes. |
| **Lack of strict business validations** | **RESOLVED** | Enforced across Sprints 2 and 3: strict check-in/out date overlap checks, room availability locking, room status consistency (Bug #59 resolved: rooms with active bookings cannot be moved to maintenance), and non-negative finance record validation with idempotent reminder payments. |
| **No automated software testing** | **RESOLVED** | Built an automated test suite across Sprints 2 and 3 (JUnit 5, MockMvc, Spring Boot Test, and Playwright E2E) reaching **>82% JaCoCo coverage**, integrated into the CI pipeline (GitHub Actions). |
| **Monolithic backend controller debt** | **RESOLVED** | Refactored `HotelController` (~1,000 lines) into decoupled controllers and domain service layers (TT-01) in Sprint 3. |
| **Local-only execution** | **RESOLVED** | Dockerized architecture deployed to a public cloud provider with managed PostgreSQL, Nginx reverse proxy, and HTTPS termination in Sprint 3. |
| **No real payment gateway integration** | *Pending (Future)* | Balances and payments are recorded and tracked through internal accounting logic. Real payment gateway integration (Wompi / PSE / credit card processing) is deferred to Sprint 4 / Roadmap. |
| **No automated external notifications** | *Pending (Future)* | Alerts and reminders are displayed in-app. Automated SMS, email confirmations, or WhatsApp notifications remain planned for future releases. |
| **Single-property architecture** | *Design Decision* | The system remains single-tenant, intentionally tailored to the scale, operational reality, and budget of Hotel Lindomar (~20–40 rooms). |
| **Rule-based virtual assistant** | *Maintained* | The guest assistant operates via predefined conversational intents and keyword flows. Integration with an external LLM / conversational AI is reserved for a future iteration. |
| **Channel Manager integration** | *Pending (Future)* | Two-way external synchronization with OTAs (Booking.com, Airbnb) via iCal or channel manager APIs remains a future roadmap item. |

---

### Non-Functional Requirements Evolution

* **Security:** **Addressed.** BCrypt password encryption and server-side RBAC authorization are fully functional. Plain-text vulnerability identified in Sprint 0 is eliminated.
* **Usability & UX:** **Validated.** Evaluated through a formal usability test protocol with 5 target users in Sprint 3, achieving a System Usability Scale (SUS) score of **84.5 / 100 (Grade A)**.
* **Accessibility:** **Enhanced.** Addressed in Sprint 3 with improved contrast ratios, semantic HTML tags, ARIA attributes for screen readers, and full keyboard navigation across the guest booking flow.
* **Maintainability & CI:** **Consolidated.** Decoupled three-tier architecture running automated formatting (Spotless), static analysis (Checkstyle & ESLint), and continuous integration builds on every Pull Request.
---

## 2. What the Full Solution would add

| Area | Full solution |
|---|---|
| **Security** | Spring Security + JWT/OAuth2, password hashing (BCrypt/Argon2), server-side role-based access control (`@PreAuthorize`), session expiration/refresh, CSRF/XSS protection, rate limiting. |
| **Payments** | Real payment gateway integration (Stripe, PayU, Wompi, etc.), automatic reconciliation, electronic invoicing. |
| **Reservations** | Real-time availability engine with overlap locking, dynamic seasonal pricing, controlled overbooking, configurable cancellation policies. |
| **Notifications** | Email/SMS/push for confirmations, check-in/out reminders, task and request alerts, WhatsApp Business integration if applicable. |
| **Operations** | Housekeeping module with per-room checklists, preventive maintenance, inventory/supplies management, staff shift scheduling. |
| **Finance** | Full accounting (accounts receivable/payable), tax reporting, integration with external accounting systems, bank reconciliation. |
| **Analytics** | Dashboard with historical metrics (occupancy, RevPAR, ADR), exportable reports, forecasting. |
| **Multi-property** | Multi-tenant / multi-property support with independent configuration per property. |
| **External integrations** | Channel manager (Booking.com, Expedia, Airbnb), third-party PMS, CRM. |
| **Quality** | Automated test suite (unit, integration, E2E), CI/CD, monitoring and logging (observability), separate environments (dev/stage/prod). |
| **Assistant** | Real conversational assistant (LLM) with guest and reservation context, not just keyword rules. |
| **Accessibility & scalability** | WCAG compliance, scalable architecture (queues, caching, load balancing), automated backups and disaster recovery plan. |

---

## 3. Summary of the cut line

The MVP covers the **end-to-end functional flow** (guest books → employee
handles → administrator manages) with real, persisted data, but **it is not
secure or production-ready**. The full solution adds the security, payments,
external integrations, scalability, and operational quality layers a real
hotel needs to run in production.

## System Dimensions and Non-Functional Requirements

Lindomar is a small/medium-sized hotel, so the expected system dimensions are deliberately modest. This is a design decision, not a limitation: it justifies keeping the architecture simple and the operating cost low.

| Dimension | Estimate |
|---|---|
| Rooms | ~20–40 |
| Concurrent employees | 5–15 |
| Administrators | 1–3 |
| Registered guests | Hundreds, with gradual growth |
| Concurrent users at peak hours | < 50 |
| Expected response time | < 2 s per page · < 500 ms per simple CRUD operation |
| Availability | High during hotel service hours; no mission-critical 24/7 guarantee required |

**Additional non-functional requirements:**

- **Security:** the current prototype stores passwords in plain text and does not verify role permissions on the server side (it only hides options in the frontend menu). This is acceptable for a demo, **but it is a critical requirement to solve before any real use** (see [HU-22](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/22) and [HU-24](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/24)).
- **Usability:** simple wording, clear iconography and short forms, designed for an administrator without technical experience. This principle is already applied consistently across the prototype.
- **Accessibility:** pending formal evaluation (color contrast, keyboard navigation, font sizes); a review with the UX/UI team is recommended for an upcoming sprint.
- **Maintainability:** a simple three-layer architecture (frontend / API / database), with no microservices or message queues, matching the size of both the team and the hotel.
- **Operating cost:** the solution runs with `docker compose up` and can be self-hosted on a small server or a low-cost VPS, with no dependency on expensive cloud services.

## Domain Modeling

The domain model identifies the main business entities of the **Lindomar Hotel Management System** and the relationships between them. It provides a conceptual representation of the hotel's business processes without focusing on implementation details, serving as the foundation for the system design and future database development.

### Main Entities

- **Guest:** Represents customers who register in the system and make room reservations.
- **Reservation:** Stores booking information, including check-in/check-out dates and reservation status.
- **Room:** Represents hotel rooms, including their number, type, price, and availability status.
- **Administrator:** Represents users responsible for managing hotel operations and assigning tasks.
- **Employee:** Represents hotel staff responsible for carrying out operational tasks.
- **Task:** Represents activities assigned by administrators to employees.

### Main Relationships

- A **Guest** can make multiple **Reservations**, while each reservation belongs to a single guest.
- Each **Reservation** is associated with one **Room**, while a room can be booked through multiple reservations over time.
- An **Administrator** can assign multiple **Tasks**.
- An **Employee** can perform multiple **Tasks**.

### Entity-Relationship Diagram

The following Entity-Relationship (ER) diagram illustrates the main entities, their attributes, and the relationships that define the business domain of the Lindomar Hotel Management System.

<img width="685" height="471" alt="image" src="https://github.com/user-attachments/assets/9e12e15a-a7a6-4765-bd95-b6a888041490" />

## Component Description

A component is a modular part that performs a specific function within the system and interacts with other components through interfaces. The following table lists the components and subsystems of the architecture, together with the technology used to implement each one:

| Component | Technology | Responsibility |
|---|---|---|
| **Web Frontend** | React 18 + Vite, `lucide-react` icons | Single-page application (SPA) containing the three experiences (guest, employee, administrator); consumes the backend REST API |
| **Web server / proxy** | Nginx | Serves the compiled static frontend files and forwards `/api/*` requests to the backend |
| **Backend API** | Java 21 + Spring Boot 3.3.2 (Spring Web, Spring Data JPA) | Exposes the REST endpoints (`/api/...`), holds the business logic (availability filters, balance calculation, cleaning-staff estimation, information assistant) and data access through JPA |
| **Database** | PostgreSQL 16 | Persistent storage for every domain entity, with sample data loaded by `SeedData` |
| **Orchestration** | Docker Compose | Starts and connects the three services (`postgres`, `backend`, `frontend`) on a single network with one command |

The **Backend API** is internally organised into functional modules, each backed by its own JPA repository:

| Module | Main endpoints | Repository |
|---|---|---|
| Authentication and Accounts | `/api/auth/login`, `/api/users` | `UserRepository` |
| Rooms and Availability | `/api/rooms`, `/api/rooms/all` | `RoomRepository` |
| Reservations | `/api/reservations` | `ReservationRepository` |
| Service Requests | `/api/requests` | `RequestRepository` |
| Staff Tasks | `/api/tasks` | `TaskRepository` |
| Finance | `/api/finance` | `FinanceRepository` |
| Indicators and Assistant | `/api/dashboard`, `/api/assistant` | *(reads from the repositories above)* |

This is a **three-layer architecture** (presentation / business logic / data), intentionally simple and consistent with the principle of not over-engineering the solution for a hotel of this size.

## System Component Diagram

![Lindomar system component diagram](https://raw.githubusercontent.com/wiki/jose1uis/HOTELE_PI2_LINDOMAR/component-diagram.png)

The diagram uses the UML *lollipop* notation: the **solid line** connects a component to the interface it **provides**, and the **dashed line** shows which component **requires** it.

| Subsystem | Components | Provided interfaces |
|---|---|---|
| **Guest Portal** | Room Search · Reservations · Service Request | *Manage Reservations* |
| **Administration** | Rooms · Finance · Accounts | *Browse Rooms* · *Record Transactions* |
| **Hotel Operations** | Request Inbox · Staff Tasks | *Handle Requests* · *Manage Tasks* |

Two dependencies are worth highlighting because they correspond to the gaps closed in the `PROTOTIPO_2` branch:

- *Service Request* → **Handle Requests**: the guest's request now reaches the staff inbox ([HU-17](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/17)).
- *Reservations* → **Record Transactions**: a confirmed reservation automatically generates the income entry in the balance ([HU-14](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14)).

### Deployment View

How those subsystems map onto the project's actual infrastructure:

```mermaid
flowchart TB
    subgraph Client
        B["User's browser<br/>(guest / employee / administrator)"]
    end

    subgraph "Docker Compose — internal network"
        F["Frontend<br/>Nginx + React (static build)<br/>port 3000→80"]
        API["Backend API<br/>Spring Boot (Java 21)<br/>port 8080"]
        DB[("PostgreSQL 16<br/>persistent volume")]
    end

    B -->|"HTTP :3000"| F
    F -->|"proxy_pass /api/*"| API
    API -->|"JPA / JDBC"| DB
```

**Design rationale:** a monolithic three-layer architecture contained in Docker Compose was chosen because:

1. The size of the hotel (see dimensions above) does not justify microservices or distributed infrastructure.
2. Nginx as a *reverse proxy* serves the frontend and routes the API under the same origin, avoiding extra CORS configuration in production.
3. PostgreSQL is a robust, free relational database, well suited to a domain model with clearly defined and related entities.
4. The whole system is deployed with a single command (`docker compose up`), which matters because the hotel administrator has no technical background.

# Mockups

## Interactive Prototype

### Access

**Login and registration**
Split-screen sign-in page: hotel branding and value proposition on the left, credentials form with a registration link and three demo-account shortcuts (Guest, Employee, Administrator) on the right.

<img width="959" height="414" alt="image" src="https://github.com/user-attachments/assets/012430ff-0676-412c-bb3c-5a47fc028533" />

### Guest Experience

**Guest home**
Personalized dashboard greeting the guest by name, with a summary card offering a quick room search and a section previewing their next stay.

<img width="959" height="414" alt="image" src="https://github.com/user-attachments/assets/4fac5917-241c-4376-aa1e-24a2ae4c1f2d" />

**Rooms**
Room search with filters for dates, type, capacity, price, balcony, and pets, plus a toggle between list and floor-map views; results are shown as cards with type, capacity, amenities, and availability status.

<img width="959" height="416" alt="image" src="https://github.com/user-attachments/assets/a24fcd60-2aad-496f-ad68-e5bd32ebff8f" />

**My reservations**
List view of the guest's bookings and their status; shown here in its empty state before any reservation has been made.

<img width="959" height="411" alt="image" src="https://github.com/user-attachments/assets/d07adc9d-5b72-46e5-8970-6ce148ee5486" />

**Room service (Atención)**
Request form for room attention, letting the guest specify the room number, request type, and notes, alongside a panel tracking the status of recent requests.

<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/5b9a1448-68c8-42a1-9efa-d6746665fca0" />

**Assistant**
Chat-style assistant that answers common questions about hotel services, with suggested prompts such as breakfast hours, pet policy, check-in time, and pool hours.

<img width="959" height="410" alt="image" src="https://github.com/user-attachments/assets/42cc0e69-e000-46e5-bc16-c4f2e3e45fd2" />

### Employee Experience

**Employee tasks**
Employee's personal task dashboard with a completion-percentage ring and tasks grouped by status (pending, in progress, completed), each with an action to update it.

<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/638ff3b0-561b-494d-895e-277866e912e1" />

**Employee requests**
Staff view of guest requests awaiting attention, shown here in its empty state with nothing pending.

<img width="959" height="411" alt="image" src="https://github.com/user-attachments/assets/18677b53-e4f0-424e-a878-a7e46a7ff69c" />

### Administrator Experience

**Admin overview**
Operational dashboard summarizing the day's activity: current occupancy, active reservations, open requests, and financial balance, plus an occupancy bar and staffing estimate.

<img width="959" height="411" alt="image" src="https://github.com/user-attachments/assets/fa340e56-0692-48fa-9398-a1940debfc81" />

**Admin room management**
Full inventory table of the hotel's rooms, showing type, capacity, price, amenities, and status, with actions to edit or delete each room and create new ones.

<img width="959" height="410" alt="image" src="https://github.com/user-attachments/assets/89c8d30c-6706-458c-9197-7d2a8a4d526b" />

**Admin reservations**
Table listing all guest reservations with their dates, total, and status; shown here in its empty state with no bookings yet.

<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/212983f6-a1fa-4aee-9266-d702018fd125" />

**Admin requests**
Overview of open, in-progress, and resolved guest requests, shown in its empty state with nothing pending.

<img width="959" height="409" alt="image" src="https://github.com/user-attachments/assets/672b229f-5af3-4305-ac3b-cd970e047a0c" />

**Team and users**
Directory of registered accounts showing each person's name, contact info, and assigned role (Guest, Employee, or Administrator).

<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/dc206b88-5d26-4cba-b51f-4220477afc09" />

**Admin task management**
Panel for assigning staff tasks, listing each task's priority, description, assignee, due date, and current status, with an option to create new tasks.

<img width="959" height="409" alt="image" src="https://github.com/user-attachments/assets/c3009e27-f1d0-4f44-8c5d-774e2bb5d0a1" />

**Finance**
Financial control panel showing total income, expenses, and balance, along with scheduled expense reminders and a one-click action to log each payment.

<img width="959" height="413" alt="image" src="https://github.com/user-attachments/assets/afff4612-75bb-4da3-ad09-10426cd2fa57" />

## Prototype Testing

Testing was carried out manually on the running prototype, exercising the main flow of each role and verifying that the system responds correctly and that role restrictions are respected.

### Test Environment

| Item | Detail |
|---|---|
| Frontend | React + Vite, served through Nginx on port 3000 |
| Backend | Spring Boot (REST API) on port 8080 |
| Database | PostgreSQL 16 with a persistent volume |
| Deployment | Docker Compose (`docker compose up --build`) |
| Test accounts | guest@lindomar.co, employee@lindomar.co, admin@lindomar.co (password: demo123) |

### Test Cases

| ID | Role | Scenario | Expected Result | Status |
|---|---|---|---|---|
| TC-01 | Guest | Register a new account with valid data | The account is created and the session starts with the guest role | Passed |
| TC-02 | Guest | Sign in with valid credentials | The system authenticates and loads the guest experience | Passed |
| TC-03 | Guest | Sign in with invalid credentials | Access is denied and an error message is displayed | Passed |
| TC-04 | Guest | Filter rooms by type, capacity, and price | Only rooms matching the criteria are listed | Passed |
| TC-05 | Guest | Reserve an available room for valid dates | The reservation is confirmed and persisted | Passed |
| TC-06 | Guest | Attempt to reserve a room already taken for those dates | The system rejects the reservation and reports the lack of availability | Passed |
| TC-07 | Guest | Cancel an existing reservation | The reservation changes to cancelled status and the room is released | Passed |
| TC-08 | Guest | Submit a room service request | The request is registered and appears in the staff inbox | Passed |
| TC-09 | Employee | View assigned tasks | Only the tasks assigned to that employee are displayed | Passed |
| TC-10 | Employee | Update a task's status to In Progress and Completed | The change is saved and reflected in the administrator's view | Passed |
| TC-11 | Employee | Resolve a guest request from the inbox | The request changes to resolved and stops counting as pending | Passed |
| TC-12 | Administrator | Create, edit, and delete a room | Changes are applied to the inventory and visible to guests | Passed |
| TC-13 | Administrator | Assign a maintenance task to an employee | The task appears in that employee's list | Passed |
| TC-14 | Administrator | Review occupancy and operational indicators | Metrics reflect the actual state of reservations and requests | Passed |
| TC-15 | Administrator | Register an expense and review the balance | The movement is recorded and the financial summary is updated | Passed |
| TC-16 | All | Verify role-based access control | Each role only sees the sections corresponding to its permissions in the interface | Passed |
| TC-17 | All | Switch between light and dark mode | The interface changes theme consistently across every view | Passed |

### Findings

- The reservation flow works end to end, including validation of date availability and the automatic release of the room upon cancellation.
- Communication between roles is confirmed: a guest request reaches the staff inbox, and a task assigned by the administrator appears for the corresponding employee.
- Room availability is built from the hotel's real inventory, so changes made by the administrator are immediately reflected for guests.
- A blank-screen issue when navigating between views was identified and corrected during this sprint.

### Known Limitations

This prototype uses simplified authentication for demonstration purposes. Before moving to production, the following must be addressed:

- Implement Spring Security with encrypted passwords and server-side session management.
- Validate permissions on the server, not only in the interface (see HU-22 and HU-24).
- Define stricter business rules for reservation modification and cancellation policies.
- Add automated test coverage (unit and integration) to complement manual testing.
