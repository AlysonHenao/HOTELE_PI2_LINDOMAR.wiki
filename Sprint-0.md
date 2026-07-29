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

### Glossary of Terms

## Section 2. Needs Assessment

### Functional Requirements

### Competitive Analysis

## Section 3. User Story Mapping and Product Backlog

### Story Mapping

### Product Backlog

### Sprint 1 Planning

# Architectural Design

## Scope

## System Dimensions and Non-Functional Requirements

## Domain Modeling

## Component Description

## System Component Diagram

# Mockups

## Interactive Prototype

## Prototype Testing