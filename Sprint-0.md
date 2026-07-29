# Product Definition

## Section 1. Project Overview

### Problem Description and Software Solution
**Problem Description:**
Nowadays, digital transformation has led customers to expect fast, secure, and convenient ways to book hotel accommodations. However, many small and medium-sized hotels still manage reservations through phone calls, emails, messaging applications, or manual records. These methods make it difficult to keep track of room availability, increase the risk of booking errors, and reduce operational efficiency.

Hotel Lindomar faces the need to modernize its reservation and management processes by implementing a centralized digital platform. Currently, room availability, reservation management, maintenance requests, and communication between administrators and employees are handled through disconnected processes, making daily operations more time-consuming and prone to human error.

The main problems identified include:

- Difficulty in monitoring room availability in real time.
- Risk of duplicate reservations and occupancy inconsistencies.
- Manual processes for updating room information, prices, and services.
- Lack of an online platform where guests can independently search and book rooms.
- Absence of a structured system to manage maintenance and repair requests.
- Inefficient communication between administrators and hotel employees.
- No role-based access control, allowing users to potentially access information or functionalities beyond their responsibilities.

These challenges negatively impact both customer satisfaction and the hotel's internal operations, resulting in delays, administrative errors, inefficient communication, and lower service quality.


**Software Solution:**
To address these challenges, a web-based Hotel Management System will be developed for Hotel Lindomar. The application will centralize reservation management, hotel administration, and operational processes within a single platform that is accessible from any device with an internet connection.

The system will feature an intuitive interface and implement Role-Based Access Control (RBAC), ensuring that every user can only access the functionalities corresponding to their assigned role. This approach improves security, simplifies system administration, and enhances the overall user experience.

_Guest_

Guests will be able to create an account and log in to access the reservation system. The platform will allow them to:

- Check room availability in real time.
- Search for rooms using filters such as:
  - Single room.
  - Double room.
  - Room with a balcony.
  - Room without a balcony.
  - Pet-friendly rooms.
  - Number of guests.
  - Price range.
  - Included services and amenities.
- View detailed room information, including descriptions, images, pricing, and available services.
- Make reservations securely.
- View their reservation history.
- Modify or cancel reservations according to the hotel's policies.
- Manage their personal profile information.

_Administrator_

Administrators will have full access to the system and will be responsible for managing the hotel's daily operations. Their responsibilities include:

- Managing hotel rooms.
- Creating, editing, and removing room information.
- Updating room prices, features, and services.
- Controlling room availability.
- Managing all customer reservations.
- Approving, modifying, or canceling reservations when necessary.
- Creating maintenance and repair requests for hotel facilities and rooms.
- Assigning maintenance tasks to employees.
- Sending notifications regarding pending tasks.
- Managing employee accounts and permissions.
- Monitoring occupancy, reservations, and room status through administrative reports.

_Employee_

Employees will only have access to the functionalities required to perform their operational duties. Their responsibilities include:

- Receiving notifications sent by administrators.
- Viewing assigned tasks.
- Accessing maintenance and repair requests.
- Updating the status of assigned tasks (Pending, In Progress, or Completed).
- Adding comments or observations about completed work.
- Accessing only the information necessary to perform their responsibilities.

**Role-Based Access Control**

The application will implement a Role-Based Access Control (RBAC) model to ensure security and proper information management.

- _Guest:_ Access only to profile management and reservation-related features.
- _Employee:_ Access only to assigned operational tasks and administrator notifications.
- _Administrator:_ Full access to all management and administrative functionalities.

This separation of permissions prevents unauthorized modifications, improves system security, and ensures that each user interacts only with the features required for their responsibilities.

### Project Members and Roles
| Team Member | Primary Role | Secondary Role | Responsibilities | Email |
|-------------|--------------|----------------|------------------|-----|
| Alyson Henao | Scrum Master | Software Architect (when required) | Lead the Scrum methodology, plan and facilitate team meetings, remove impediments, monitor the project's progress, and support the definition of the system architecture when necessary. | adhenaof@eafit.edu.co |
| Emily Cardona | UX/UI Designer | Tester | Design the user experience and interface, create prototypes, validate the platform's usability, and participate in functional testing to ensure the application meets the established requirements. | ecardonac2@eafit.edu.co |
| Julián Jiménez | Software Developer | — | Implement the system's functionalities, develop both the frontend and backend according to the project plan, fix bugs, and participate in the integration of the software components. | jjimenezg3@eafit.edu.co |
| José Luis Restrepo | Software Developer | Software Architect (when required) | Develop the system's functionalities and collaborate on the software architecture design by defining the technical structure, technologies, and development best practices. | jlrestrepot@eafit.edu.co |
| Fabiola Valencia | UX/UI Designer | Tester | Design intuitive, user-centered interfaces, create prototypes, validate the user experience, and perform functionality and usability testing to ensure the quality of the final product. | fvalenciab@eafit.edu.co |

### Target Audience and Context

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