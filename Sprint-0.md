# Product Definition

## Section 1. Project Overview

### Problem Description and Software Solution
#### Problem Description
Hotel Lindomar currently lacks an integrated platform to manage reservations, room availability, and internal hotel operations. Most of these processes depend on manual procedures or disconnected tools, making it difficult to keep information updated and increasing the possibility of operational errors. Guests do not have an online platform where they can easily browse available rooms, compare room features, or complete reservations according to their preferences. Likewise, administrators need a centralized system to oversee hotel operations, while employees require a structured way to receive and manage daily tasks such as maintenance requests. These limitations affect both customer satisfaction and operational efficiency by increasing response times, reducing information accuracy, and making communication between staff members more difficult.

#### Software Solution
The proposed solution is the development of *Lindomar Hotel Management System*, a web-based application that centralizes reservation management and hotel operations into a single platform. The system will provide a secure and intuitive environment where each user interacts according to their assigned role through a *Role-Based Access Control (RBAC)* model. Three user roles are defined:


* **Guest:** Guests will be able to register, log into the platform, browse available rooms, and make reservations according to their preferences. The reservation process will allow users to filter rooms by different characteristics, including room type, balcony availability, pet-friendly options, capacity, price, and additional services. They will also be able to review, modify, or cancel their reservations when permitted.
* **Administrator:** Administrators will manage the hotel's daily operations through a dedicated dashboard. They will control room availability, manage reservations, update room information, assign maintenance tasks, monitor occupancy, and manage employee accounts and permissions.
* **Employee:** Employees will access operational functionalities only. They will receive notifications from administrators, review assigned maintenance or repair tasks, update the progress of each activity, and report when tasks have been completed.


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

#### Guest Interaction

1. The guest accesses the hotel website.
2. If the guest does not have an account, they register; otherwise, they log in.
3. The system authenticates the guest and grants access to guest functionalities.
4. The guest browses the available rooms.
5. The guest can filter rooms by:
   - Room type
   - Price
   - Capacity
   - Balcony availability
   - Pet-friendly option
   - Additional services
6. The guest selects a room and proceeds with the reservation.
7. The system verifies the room's availability for the selected dates.
8. If the room is available, the reservation is confirmed and stored in the database.
9. The guest can later review, modify, or cancel reservations when hotel policies allow.

---

#### Administrator Interaction

1. The administrator logs into the system.
2. The system authenticates the administrator and displays the administrative dashboard.
3. The administrator manages room information, including creating, updating, deleting, and changing room availability.
4. The administrator manages guest reservations.
5. The administrator assigns maintenance or repair tasks to employees.
6. The administrator monitors room occupancy and hotel operations.
7. The administrator manages employee accounts and their permissions.
8. The system saves all changes and notifies employees whenever a new task is assigned.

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

### Story Mapping

https://miro.com/app/board/uXjVH1ULqws=/?share_link_id=752436836137

### Product Backlog

### Sprint 1 Planning

# Architectural Design

## Scope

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
<img width="1600" height="760" alt="image" src="https://github.com/user-attachments/assets/79287c80-2fff-4662-9401-50cd2b27663b" />

<img width="1600" height="754" alt="image" src="https://github.com/user-attachments/assets/167b7eb9-aab3-492c-bd22-81ff7a2e0cab" />

<img width="1600" height="759" alt="image" src="https://github.com/user-attachments/assets/7cde41b5-b594-4fd9-bd2d-7a1b9d8c6d4c" />


## Prototype Testing