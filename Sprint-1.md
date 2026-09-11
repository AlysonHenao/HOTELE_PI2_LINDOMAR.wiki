# First Version of the Business Case

## Section 1. Business Description

### Business Description

Hotel Lindomar manages its reservations and internal operations manually, which generates errors, delays, and poor communication among staff. Guests do not have an online platform to search for and book rooms, while administrators and employees lack centralized tools to operate the hotel.

To address this problem, the Lindomar Hotel Management System is proposed, a web application with Role-Based Access Control (RBAC):

* _Guest:_ searches, filters, and books rooms; manages their reservations.
* _Administrator:_ manages rooms, reservations, occupancy, employees, and maintenance tasks from a dashboard.
* _Employee:_ receives and updates assigned maintenance tasks.

### Mission and Vision

* **Mission:** To provide our guests with a comfortable, warm, and reliable lodging experience, where every detail —from booking to check-out— reflects genuine attention and quality service. We aim for every guest to feel welcomed and supported throughout their stay, backed by a committed team and an organized internal operation.

* **Vision:** To be recognized as a leading hotel within our category, standing out for the quality of our service, the consistent satisfaction of our guests, and the strength of our internal management. We aim to grow sustainably while maintaining the closeness and personalized attention that distinguish us, even as the operation becomes more complex.

* **Alignment with the proposed solution:** To fulfill this mission and vision, Hotel Lindomar needs its internal operation to function in an organized way and without errors that negatively affect the guest experience. The Lindomar Hotel Management System addresses this need by centralizing reservation management, room availability, and staff tasks, allowing the team to dedicate more time and attention to guests instead of relying on disconnected and manual processes.

* **Value Proposition:** For Hotel Lindomar, the value proposition lies in having a simple, accessible tool adapted to its size, allowing it to maintain the quality of service pursued in its vision without assuming the complexity or cost of enterprise software designed for larger hotel chains.

## Section 2. Market Analysis

### Market Research

Behind the figures of the Colombian hotel industry, there is a situation that particularly affects small hotels. For a hotel such as Lindomar, lower occupancy means empty rooms and reduced revenue, while payroll, utilities, and maintenance expenses continue.

Colombia has experienced a decline in hotel occupancy, decreasing from **61.4% in 2022 to 47.4% during the first half of 2026**, according to DANE data and Cotelco analyses. This situation has a stronger impact on small establishments, which report lower occupancy levels than larger hotels.

In addition, rising labor costs and the growth of informal accommodation have created additional pressure on these businesses. For this reason, improving operational efficiency has become increasingly important. An incorrect reservation, a task lost among WhatsApp messages, or a guest request that is not addressed on time can represent financial losses for the hotel.

The market already demonstrates an interest in implementing technology. Solutions such as **LobbyPMS** and **MiniHotel PMS** show that small hotels are willing to use digital tools when they are simple and affordable.

However, many of these platforms focus mainly on reservations, billing, and integration with platforms such as Booking or Expedia. Lindomar seeks to complement this approach by placing greater emphasis on the **internal operation of the hotel**, including employee coordination, guest requests, and the monitoring of cleaning and maintenance tasks.

#### References

- Asociación Hotelera y Turística de Colombia (Cotelco). (2026). *Reports and analyses on the behavior of the tourism accommodation sector in Colombia*. https://cotelco.org/

- Departamento Administrativo Nacional de Estadística (DANE). (2026). *Monthly Accommodation Survey (EMA)*. https://www.dane.gov.co/index.php/estadisticas-por-tema/servicios/encuesta-mensual-de-alojamiento-ema

- Forbes Colombia. (2026). *Information and analysis regarding the decline in occupancy, revenue, and employment in the Colombian hotel sector*.

- Hosteltur. (2026). *Analysis of trends, technology, and digital transformation in the hotel industry*.

- Infobae Colombia. (2026). *Coverage of the decline in hotel occupancy, revenue, and the situation of formal accommodation in Colombia during the first half of 2026*.

- La FM. (2026). *Coverage of the hotel industry situation, occupancy, revenue, and employment during 2026*.

- Loggro. (2026). *Technology solutions for business management and digitalization*.

- LobbyPMS. (2026). *Hotel management platform: reservations, rooms, sales channels, billing, and reports*. https://lobbypms.com/

- Mini Hotel Colombia. (2026). *PMS solution for the management of small hotels and accommodation businesses*.

- Observatorio de Turismo – Proyecto Armenia. (2026). *Information and analysis on tourism and accommodation sector behavior and trends*.

- Portafolio. (2026). *Analysis of the economic and tourism performance of the Colombian hotel sector*.

- Hosroom. (2026). *Technology solutions for hotel and accommodation management*.

### Market Segmentation

To define Lindomar's market, two main factors are considered: **hotel size and level of digitalization**.

**By size**, the primary segment consists of hotels with **20 to 40 rooms**, since they have enough activity to require a management tool but generally do not have the budget or need for complex enterprise systems.

| Segment | Rooms | Why does it matter? |
|---|---|---|
| Micro-hotels / hostels | 1–20 | They have similar needs, but their budget may limit software adoption. |
| **Small hotels (target)** | **20–40** | **Lindomar's primary segment and aligned with the sizing defined in Sprint 0.** |
| Medium-sized hotels | 51–150 | Potential future market, although many already use commercial PMS solutions. |
| Large hotels / chains | +150 | Outside the initial scope because they generally use more robust enterprise systems. |

According to the level of digitalization, three groups can be identified:

- **Hotels that operate manually:** use Excel, WhatsApp, and notebooks to organize reservations and tasks.
- **Hotels that use OTAs:** have a presence on platforms such as Booking or Airbnb but still manage much of their internal operation manually.
- **Hotels with PMS systems:** have digitalized reservations and other processes but may still experience difficulties coordinating internal tasks.

For this reason, Lindomar will initially focus on **independent hotels with 20 to 40 rooms in Colombia** that need a simple and affordable solution to organize their operations.

### Target Customers

#### Hotel Administrator — the person who decides whether to purchase the system

This person is the hotel owner, manager, or administrator. They are responsible for controlling reservations, availability, employees, and daily operational issues. Currently, this information may be distributed across Excel files, WhatsApp conversations, and other tools.

Lindomar seeks to simplify their work by providing a clear view of reservations, available rooms, and pending tasks without requiring advanced technical knowledge. The goal is for the administrator to be able to implement and use the system easily.

#### Guest — the person who books directly

The guest is the person who uses the platform to search for and make a reservation. They want to quickly find a room according to characteristics such as price, capacity, balcony availability, or whether pets are allowed.

During their stay, the guest can also use Lindomar to submit requests and communicate with the hotel in a more organized way.

#### Employee — the person who uses the system every day

This mainly refers to cleaning and maintenance staff. Currently, employees may receive instructions through messages or verbally, which makes it easier for some tasks to be forgotten or not properly tracked.

With Lindomar, employees can review their assigned tasks, understand what must be completed, and update task status once work is finished, also making it easier for administrators to monitor progress.

For this reason, Lindomar aims to **connect reservation management with the hotel's daily operations**, reducing manual processes and improving communication among administrators, employees, and guests.

# Section 3. Functional Test Case Design

## 3.1. Execution Information

- **Application evaluated:** Hotel Lindomar
- **Test environment:** Local (`localhost:3000`)
- **Browser:** Google Chrome
- **Execution date:** 09/09/2026
- **Test type:** Manual functional testing
- **Evidence:** Screenshots collected during test execution

> **Result convention:** `Passed` indicates that the observed behavior meets the evaluated functional criterion. `Failed` indicates a difference from the acceptance criterion. `Not executed` is used when the available evidence does not sufficiently demonstrate the complete execution of the test case.

---

## Test Cases (CP)

### HU-01: Guest Registration

**CA-01:** Given that the user does not have an account, when they complete the registration form with valid information, then the system creates the account and allows the user to log in.  
**CA-02:** Given that the email is already registered, when the user attempts to register using that email, then the system displays an error and does not create a duplicate account.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-01 | CA-01 | Go to **Register** → enter valid name, email, phone number, and password → submit | Account is created and access to the system is granted | The form was completed correctly and the system created the account, subsequently displaying the guest dashboard | **Passed** |
| CP-02 | CA-02 | Register using an existing email, for example `huesped@lindomar.co` | Error message and duplicate account is not created | The system displayed the message **“An account is already registered with that email”** | **Passed** |
| CP-03 | CA-01 | Submit the form with required fields empty or with a password that is too short | Validation message and account is not created | The system displayed required-field validation and the message **“The password must be between 6 and 72 characters”** | **Passed** |

#### HU-01 Evidence

**CP-01 – Registration with valid data**

<p align="center"><img src="https://github.com/user-attachments/assets/4c99b210-b329-4916-9909-1de8f2b7f347" alt="CP-01 - Registration with valid data" width="900"></p>

**CP-01 – Account created and access to the guest dashboard**

<p align="center"><img src="https://github.com/user-attachments/assets/ce3dd6fd-c842-44ec-9e4e-81064991f7bb" alt="CP-01 - Account created and dashboard access" width="900"></p>

**CP-02 – Registration attempt with a duplicate email**

<p align="center"><img src="https://github.com/user-attachments/assets/02abdcc0-fa8e-4765-9e96-4517fd2df0f4" alt="CP-02 - Duplicate email" width="900"></p>

**CP-03 – Password too short**

<p align="center"><img src="https://github.com/user-attachments/assets/db41eee1-84ed-4fe3-a192-469a11a516f8" alt="CP-03 - Password too short" width="500"></p>

**CP-03 – Required field left empty**

<p align="center"><img src="https://github.com/user-attachments/assets/afdb02d9-5268-4a35-8f07-1ffdec088056" alt="CP-03 - Required field left empty" width="500"></p>

---

### HU-02: Login

**CA-01:** Given a registered user, when they enter valid credentials, then they access the dashboard corresponding to their role (guest/employee/administrator).  
**CA-02:** Given invalid credentials, when the user attempts to log in, then the system displays an error and denies access.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-04 | CA-01 | Log in with `huesped@lindomar.co` / `demo123` | Access the guest dashboard | The system authenticated the guest and displayed the dashboard corresponding to the guest role | **Passed** |
| CP-05 | CA-01 | Log in with `empleado@lindomar.co` / `demo123` | Access the employee dashboard | The system authenticated the employee and displayed the **My Tasks** module | **Passed** |
| CP-06 | CA-01 | Log in with `admin@lindomar.co` / `demo123` | Access the administrator dashboard | The system authenticated the administrator and displayed the **Operational Overview** | **Passed** |
| CP-07 | CA-02 | Log in using an incorrect password | Error message and access denied | The system displayed **“Incorrect email or password”** and did not start a session | **Passed** |

#### HU-02 Evidence

**CP-04 – Login as guest**

<p align="center"><img src="https://github.com/user-attachments/assets/7e5ca4f4-e689-4d77-bca8-55921665d09e" alt="CP-04 - Guest login" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5532376e-8f37-4378-ad05-9960def7b10f" alt="CP-04 - Guest dashboard" width="900"></p>

**CP-05 – Login as employee**

<p align="center"><img src="https://github.com/user-attachments/assets/efd49489-4079-4fa1-aa5e-5a21f6f9b60f" alt="CP-05 - Employee login" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5fffe514-c9fc-429a-bb51-793548a2423d" alt="CP-05 - Employee dashboard" width="900"></p>

**CP-06 – Login as administrator**

<p align="center"><img src="https://github.com/user-attachments/assets/b7467cf0-5159-4778-a95f-d50801faed52" alt="CP-06 - Administrator login" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/38e64d32-5c4e-49cb-abbe-bb22b9abd241" alt="CP-06 - Administrator dashboard" width="900"></p>

**CP-07 – Incorrect credentials**

<p align="center"><img src="https://github.com/user-attachments/assets/4460459a-21cb-4ab8-abc8-53b54b3188c1" alt="CP-07 - Incorrect credentials" width="500"></p>

---

### HU-04: Search Available Rooms

**CA-01:** Given a date range and filters, when the guest performs a search, then the system displays only the available rooms that meet the selected criteria.  
**CA-02:** Given that there are no rooms matching the selected criteria, when the guest performs a search, then the system displays a “no results” message.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-08 | CA-01 | Search using valid dates and capacity/type criteria | List of available rooms that meet the criteria | The system displayed rooms 101 and 102 as available according to the selected criteria | **Passed** |
| CP-09 | CA-02 | Search using criteria that no room meets | “No results” message without errors | The system displayed **“No rooms found”** without presenting errors | **Passed** |
| CP-10 | CA-01 | Attempt to select a check-out date earlier than the check-in date | The system must prevent an invalid date combination | The check-out date selector restricts dates earlier than the check-in date, preventing an invalid search | **Passed** |

#### HU-04 Evidence

**CP-08 – Search with available results**

<p align="center"><img src="https://github.com/user-attachments/assets/69285614-dd97-4117-88df-57e6a00ecae2" alt="CP-08 - Search with available results" width="900"></p>

**CP-09 – Search without results**

<p align="center"><img src="https://github.com/user-attachments/assets/acf2441d-6c54-47d3-8a67-d6e9b9ae8955" alt="CP-09 - Search without results" width="900"></p>

**CP-10 – Date validation**

<p align="center"><img src="https://github.com/user-attachments/assets/d724fa47-2a0b-4179-9ee8-4acc4cc1820e" alt="CP-10 - Date validation" width="900"></p>

---

### HU-06: View Room Details

**CA-01:** Given that a room exists, when the guest selects it, then the system displays the information associated with the room, including its main characteristics, price, capacity, and services, and allows the guest to continue to the reservation process.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-11 | CA-01 | Select a room from the search results | Display the information associated with the room and allow the user to continue with the reservation | The modal correctly displayed the room number, type, capacity, services, dates, and price, and allowed the user to continue with the reservation process | **Passed** |
| CP-12 | CA-01 | Attempt to access a nonexistent/deleted room through a direct URL | Error or “not found” message | There is no sufficient evidence of this scenario | **Not executed** |

#### HU-06 Evidence

**CP-11 – Room information modal**

<p align="center"><img src="https://github.com/user-attachments/assets/50c76f38-fe7d-4d68-86bf-0734168d9a40" alt="CP-11 - Room information modal" width="900"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/131c1f36-a691-400e-934e-d7be8d55f504" alt="CP-11 - Room details and reservation process" width="900"></p>

---

### HU-08: Create Reservation

**CA-01:** Given an available room for the selected dates, when the guest confirms the reservation, then the system creates it and updates availability.  
**CA-02:** Given that the selected dates are already reserved, when the guest attempts to make another reservation, then the system must prevent a duplicate booking.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-13 | CA-01 | Select an available room, choose valid dates, and confirm | Reservation is created and visible in **My Reservations** | The reservation for room 102 was created for 17/09/2026 to 30/09/2026 and appears as **Confirmed** | **Passed** |
| CP-14 | CA-02 | Search again for the room using a date range that overlaps the active reservation | The reserved room must not be available for another booking | When searching using a date range overlapping the active reservation, the system did not offer the room as available, preventing double booking | **Passed** |
| CP-15 | CA-01 | Attempt to use a check-out date earlier than the check-in date during the reservation process | The system prevents creation of a reservation with invalid dates | The date control prevents selecting a check-out date earlier than the check-in date | **Passed** |

#### HU-08 Evidence

**CP-13 – Reservation confirmed in “My Reservations”**

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-13 - Reservation confirmed in My Reservations" width="900"></p>

**CP-14 – Search with overlapping dates**

<p align="center"><img src="https://github.com/user-attachments/assets/6fa760f5-2489-4cb7-8610-3b3eeb31163d" alt="CP-14 - Search with overlapping dates" width="900"></p>

**CP-15 – Preventive date validation**

<p align="center"><img src="https://github.com/user-attachments/assets/d2eee9ae-b066-4fe6-a692-ab2aff24dfaf" alt="CP-15 - Preventive date validation" width="900"></p>

---

### HU-17: Edit Room Information

**CA-01:** Given that the administrator edits the information of an existing room, when valid changes are saved, then the system updates the information.  
**CA-02:** Given that the administrator enters invalid information in one of the editable fields, when attempting to save the changes, then the system validates the information, displays the corresponding validation message, and prevents invalid data from being stored.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-16 | CA-01 | Edit the price of an existing room and save | Changes are reflected in the room inventory | The price of room 101 was changed to `$187.981` and the new value was correctly reflected in the room inventory | **Passed** |
| CP-17 | CA-02 | Enter an invalid value in a required room field and attempt to save | The system validates the value and prevents invalid information from being stored | When the room capacity was set to `0`, the system displayed the validation message indicating that the value must be greater than or equal to 1 and prevented the invalid change from being saved | **Passed** |

#### HU-17 Evidence

**CP-16 – Editing the price of room 101**

<p align="center"><img src="https://github.com/user-attachments/assets/ddd733f0-26b7-4750-b83d-d5761723066f" alt="CP-16 - Editing the price of room 101" width="900"></p>

**CP-16 – Updated price displayed in the room inventory**

<p align="center"><img src="https://github.com/user-attachments/assets/18e15ddc-35d5-45d7-92e7-b363758c554f" alt="CP-16 - Updated price displayed in the room inventory" width="750"></p>

**CP-17 – Invalid room information validation**

<p align="center"><img src="https://github.com/user-attachments/assets/2b0a6588-5568-4acc-9b6b-5222b79a92b9" alt="CP-17 - Invalid room information validation" width="900"></p>

---

### HU-18: Update Room Status

**CA-01:** Given an existing room, when the administrator changes its status, then the system stores the new status and reflects it correctly in the room inventory and availability.

**CA-02:** Given a room with an active reservation, when the administrator attempts to change the room to a status that makes it unavailable, then the system must prevent an inconsistent state or clearly handle the affected reservation. An active reservation must not remain unchanged and confirmed while the associated room is marked as unavailable.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-18 | CA-01 | Change the status of a room to **Maintenance** | The new room status is stored and reflected in the room inventory | Room 101 was changed to **Maintenance** and the inventory correctly displayed the new status | **Passed** |
| CP-19 | CA-02 | Create or identify an active reservation for a room → log in as administrator → change that room to **Maintenance** or another unavailable status → log in as the guest and review **My Reservations** | The system should prevent the conflicting status change or update/flag the affected reservation so that the reservation and room status remain consistent | The administrator was able to change the status of a room that already had an active reservation, while the guest's reservation remained **Confirmed** and unchanged in **My Reservations**, creating an inconsistency between the room status and the active reservation | **Failed** |

#### HU-18 Evidence

**CP-18 – Change of room status to Maintenance**

<p align="center"><img src="https://github.com/user-attachments/assets/195220bb-e3b0-42cb-9a15-0a0fe47220f0" alt="CP-18 - Change of room status to Maintenance" width="900"></p>

**CP-18 – Updated status displayed in the room inventory**

<p align="center"><img src="https://github.com/user-attachments/assets/5259d52e-6e33-4fb8-aa53-a36fe344464c" alt="CP-18 - Updated status displayed in the room inventory" width="750"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/1264a22c-333d-469e-acdb-c71fa498510d" alt="CP-18 - Maintenance status reflected in the system" width="900"></p>

**CP-19 – Active reservation remains confirmed after the administrator changes the room status**

<p align="center"><img src="https://github.com/user-attachments/assets/195220bb-e3b0-42cb-9a15-0a0fe47220f0" alt="CP-19 - Administrator changes room status" width="900"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-19 - Guest reservation remains confirmed" width="900"></p>

> **Finding [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59):** During the execution of CP-19 associated with HU-18/CA-02, it was identified that an administrator can change the status of a room with an active reservation to an unavailable status, while the guest's reservation remains confirmed and unchanged, creating an inconsistent state between room availability and the reservation.

---

### HU-09: View My Reservations — Additional Functional Test

**CA-01:** Given an authenticated guest with registered reservations, when the guest accesses **My Reservations**, then the system displays their reservations.  
**CA-02:** Given an authenticated guest without reservations, when the guest accesses **My Reservations**, then the system displays an informative empty state without generating errors.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-20 | CA-01 | Log in as a guest with an existing reservation and open **My Reservations** | List of reservations corresponding to the guest | Mariana Torres can view her confirmed reservation for room 102, including dates and total amount | **Passed** |
| CP-22 | CA-02 | Log in as a guest without reservations and open **My Reservations** | Empty list or informative message without errors | The system correctly displayed **“You do not have any reservations yet”** | **Passed** |

#### HU-09 Evidence

**CP-20 – Reservation visible to the guest**

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-20 - Reservation visible to the guest" width="900"></p>

**CP-22 – Guest without reservations**

<p align="center"><img src="https://github.com/user-attachments/assets/5d66aeb0-252c-4e96-919a-c57c2ebbc5f1" alt="CP-22 - Guest without reservations" width="900"></p>

---

### HU-20: View Guest Reservations

**CA-01:** Given an authenticated administrator, when the administrator views guest reservations, then the system displays the information of the registered reservations and allows the associated guest to be identified.

| CP-ID | CA | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| CP-21 | CA-01 | Log in as an administrator and open the reservations module | Display registered reservations together with guest, room, dates, total amount, and status | The administrator can view Mariana Torres' reservation; however, since only one reservation is shown in the available evidence, filtering among multiple guests is not fully demonstrated | **Not executed** |

#### HU-20 Evidence

**CP-21 – Reservation view from the administrator interface**

<p align="center"><img src="https://github.com/user-attachments/assets/53f783dd-2115-484e-92c0-7c96be423187" alt="CP-21 - Reservation view from administrator" width="900"></p>

---

## Test Execution and Error Reporting

| CP-ID | Result | Evidence | Reported Bug |
|---|---|---|---|
| CP-01 | **Passed** | E01, E02 | — |
| CP-02 | **Passed** | E03 | — |
| CP-03 | **Passed** | E04, E05 | — |
| CP-04 | **Passed** | E06, E07 | — |
| CP-05 | **Passed** | E08, E09 | — |
| CP-06 | **Passed** | E10, E11 | — |
| CP-07 | **Passed** | E12 | — |
| CP-08 | **Passed** | E13 | — |
| CP-09 | **Passed** | E14 | — |
| CP-10 | **Passed** | E15 | — |
| CP-11 | **Passed** | E16 | — |
| CP-12 | **Not executed** | No evidence | — |
| CP-13 | **Passed** | E17 | — |
| CP-14 | **Passed** | E18 | — |
| CP-15 | **Passed** | E15 | — |
| CP-16 | **Passed** | E19, E20 | — |
| CP-17 | **Passed** | E21 | — |
| CP-18 | **Passed** | E22, E23 | — |
| CP-19 | **Failed** | E22, E23, E17 | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |
| CP-20 | **Passed** | E17 | — |
| CP-21 | **Not executed** | E24 (partial evidence) | — |
| CP-22 | **Passed** | E25 | — |

### Results Summary

| Metric | Result |
|---|---:|
| Defined test cases | 22 |
| Test cases executed with sufficient evidence | 20 |
| Test cases passed | 19 |
| Test cases failed | 1 |
| Test cases not executed/fully verified | 2 |
| Pass rate over executed test cases | **95.00%** |

---

## Identified Bug Report

### BUG #59 – HU-18 / CA-02 / CP-19: Active Reservation Remains Unchanged After Room Status Is Changed

**Type:** `bug`  
**Severity:** Medium  
**Related to:** HU-18 - Update Room Status / CA-02 / CP-19

**Description:**  

During the execution of **CP-19**, corresponding to **HU-18: Update Room Status** and associated with **CA-02**, the behavior of the system was evaluated when an administrator changes the status of a room that already has an active reservation.

It was identified that the administrator can change the room to **Maintenance** or another unavailable status even though the room has an active reservation. After the status change, the guest can still access **My Reservations**, where the reservation remains **Confirmed** and unchanged.

This creates an inconsistent state between the operational status of the room and the reservation shown to the guest.

For this reason, CP-19 was marked as **Failed**, and the defect was reported through GitHub Issue **#59**.

**Steps to Reproduce:**

1. Log in as a guest.
2. Create or verify an active reservation for a room.
3. Confirm that the reservation appears as **Confirmed** in **My Reservations**.
4. Log out from the guest account.
5. Log in as an administrator.
6. Access the room management module.
7. Locate the room associated with the active reservation.
8. Change the room status to **Maintenance** or another unavailable status.
9. Save the room status change.
10. Log out from the administrator account.
11. Log back in as the guest who owns the reservation.
12. Open **My Reservations**.
13. Review the status of the reservation.

**Expected Result:**  

If a room has an active reservation, the system should prevent the administrator from changing the room to an incompatible unavailable status or clearly manage the conflict before completing the status change.

If the status change is allowed, the affected reservation must be updated, flagged, or otherwise handled so that the guest is not shown an unchanged **Confirmed** reservation for a room that is no longer operationally available.

**Actual Result:**  

The administrator can change the status of a room with an active reservation to **Maintenance** or another unavailable status.

However, the guest's reservation remains **Confirmed** and unchanged in **My Reservations**, even though the associated room is no longer available. This produces an inconsistency between room status and reservation status.

**Reported Issue:** [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59)

**Evidence:**

**Administrator changes the room status:**

<p align="center"><img src="https://github.com/user-attachments/assets/195220bb-e3b0-42cb-9a15-0a0fe47220f0" alt="CP-19 - Administrator changes room status" width="900"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5259d52e-6e33-4fb8-aa53-a36fe344464c" alt="CP-19 - Room status updated in administrator inventory" width="750"></p>

**Guest reservation remains confirmed after the status change:**

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-19 - Guest reservation remains confirmed after room status change" width="900"></p>

> **Finding [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59):** During CP-19, an inconsistency was identified between room status and reservation status. An administrator can change a room with an active reservation to an unavailable status, while the affected reservation remains confirmed and unchanged in the guest's account.

---

## Execution Conclusion

The functional tests performed successfully validated the main flows related to registration, role-based authentication, room search, room information consultation, reservation creation, room information editing, room status management, and reservation viewing.

Out of the **20 test cases executed with sufficient evidence, 19 met the expected behavior and 1 presented a difference from the acceptance criterion**, resulting in a **95.00% pass rate**.

The main finding corresponds to **HU-18: Update Room Status**, specifically **CA-02 evaluated through CP-19**. During this test, it was identified that an administrator can change the operational status of a room that already has an active reservation, while the reservation continues to appear as **Confirmed** and unchanged in the guest's **My Reservations** panel.

This creates an inconsistency between the room's operational availability and the information communicated to the guest. The defect was registered as **Bug #59** in GitHub.

**HU-17 / CP-17** was successfully validated because the system correctly rejected an invalid room capacity and prevented the invalid value from being stored.

**HU-06 / CP-11** was also successfully validated because the system displayed the main room information and allowed the guest to continue with the reservation process.

Test cases **CP-12 and CP-21** require additional execution to obtain conclusive evidence before they can be marked as passed or failed.

### HU–CP–Error Traceability

| HU | CA | CP | Bug (if applicable) |
|---|---|---|---|
| HU-01 Guest Registration | CA-01/02 | CP-01, CP-02, CP-03 | — |
| HU-02 Login | CA-01/02 | CP-04 to CP-07 | — |
| HU-04 Search Available Rooms | CA-01/02 | CP-08, CP-09, CP-10 | — |
| HU-06 View Room Details | CA-01 | CP-11, CP-12 | — |
| HU-08 Create Reservation | CA-01/02 | CP-13, CP-14, CP-15 | — |
| HU-17 Edit Room Information | CA-01/02 | CP-16, CP-17 | — |
| HU-18 Update Room Status | CA-01/02 | CP-18, CP-19 | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |
| HU-09 View My Reservations | CA-01/02 | CP-20, CP-22 | — |
| HU-20 View Guest Reservations | CA-01 | CP-21 | — |

# Software Quality

## Naming Standards

The project follows official naming standards recognized by the development community instead of defining a custom convention. This reduces the team's learning curve and enables automatic **enforcement** through static analysis tools.

#### Backend (Java 21 + Spring)

The project follows the Google Java Style Guide, complemented by Oracle's Code Conventions for the Java Programming Language.

| Element | Convention | Example |
|---|---|---|
| Classes and interfaces | `PascalCase` | `ReservationService`, `RoomRepository` |
| Methods and variables | `camelCase` | `createReservation()`, `checkInDate` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_GUESTS_PER_ROOM` |
| Packages | lowercase, no hyphens | `com.lindomar.reservations` |
| Database tables and columns | `snake_case` | `reservation_table`, `check_out_date` |

## Static Code Analysis

### Selected Tools

Since the project has two different technology stacks —backend in Java/Spring Boot and frontend in React— one static analysis tool was selected for each stack, together with an automatic formatter:

| Stack | Static Analysis | Automatic Formatter |
|---|---|---|
| Backend (Java) | **Checkstyle** | **Spotless** (with `google-java-format`) |
| Frontend (React/JS) | **ESLint** | **Prettier** |

### Rationale for Tool Selection

**Checkstyle (backend)**

Checkstyle was selected because it is one of the most widely used standards in the Java/Spring Boot community, provides a broadly adopted predefined configuration (`google_checks.xml`), and makes it possible to explicitly **enforce naming standards**, including PascalCase for classes, camelCase for methods and variables, and UPPER_SNAKE_CASE for constants.

It is configured in **strict mode based on the Google style guide**, since this is a recognized community standard and does not require the team to design rules from scratch.

**Spotless (backend)**

Spotless complements Checkstyle because Checkstyle only reports violations and does not automatically correct them. Spotless uses `google-java-format` to automatically reformat code —including indentation, spacing, and import ordering— through a single command, reducing style discussions within the team and saving manual review time during Pull Requests.

**ESLint (frontend)**

ESLint was selected with the `eslint-config-airbnb` configuration and additional React rules because it is considered a de facto standard for React/JavaScript projects. It detects common issues such as unused variables, incorrectly used hooks, and broken imports, and can enforce naming rules such as camelCase for variables/functions and PascalCase for components.

**Prettier (frontend)**

Prettier is used together with ESLint because Prettier focuses exclusively on automatic formatting —quotation marks, semicolons, line length, etc.— while ESLint focuses on code quality and correctness.

### Naming Standard Compliance

Both tools are configured to **enforce**, rather than merely suggest, the naming standards documented by the team:

- Checkstyle: the `google_checks.xml` rule set includes `MethodName`, `LocalVariableName`, `ConstantName`, and `TypeName`, which cause the build to fail when the naming rules are violated.
- ESLint: the `camelcase` and `react/jsx-pascal-case` rules are enabled in `error` mode rather than `warning`, meaning that an incorrect name causes the analysis to fail and prevents merging.

### Automatic Formatting

Both selected tools support automatic formatting:

- Backend: `mvn spotless:apply` automatically reformats the entire codebase.
- Frontend: `npm run format` (Prettier) or `npm run lint -- --fix` (ESLint) automatically correct stylistic issues that can be fixed.

### Connection to the CI Pipeline

The commands `mvn verify` —which includes Checkstyle— and `npm run lint` are integrated as jobs within the GitHub Actions pipeline (**Backend Static Analysis** and **Frontend Build & Lint**), so no Pull Request can be merged into `main` without successfully passing this analysis.

## Extras

### Branching Strategy

**Strategy used:** GitHub Flow

The Hotel Lindomar Management System follows GitHub Flow as its branching strategy because the team is small —5 members— and the project does not require multiple production versions to be maintained simultaneously.

**Workflow rules:** `main` is the only long-lived branch and must always remain in a deployable state (`docker compose up --build` must work).

Each user story or technical task is developed in a short-lived branch with a descriptive name, for example: `feature/HU-01`, `feature/TT-02`, or `feature/EXTRA-02-ci`.

Once development is complete, a Pull Request (PR) is opened toward `main`.

The PR must satisfy the Definition of Done before it can be merged: acceptance criteria completed, server-side validation implemented, tests included when applicable, and no console errors. Once the PR is approved and merged, the `feature/HU-XX` branch is deleted.

**Rationale:** GitHub Flow was selected because:

* It is simpler than GitFlow because it does not require `develop`, `release`, or `hotfix` branches, reducing management overhead for a small team.
* Unlike Trunk-Based Development, it allows code review through Pull Requests before integration into `main`, providing a quality-control checkpoint.
* It keeps `main` stable and deployable at all times, aligning with the Sprint 1 goal of maintaining a functional MVP.

### Continuous Integration Pipeline

**Tool:** GitHub Actions

The team implements a Continuous Integration pipeline using GitHub Actions, directly integrated into the project repository. The pipeline runs automatically for every Pull Request targeting `main` and verifies that the code complies with the established quality standards before merging.

**Pipeline stages (jobs)**

| Job | What it validates | Tool |
|---|---|---|
| Backend Build & Test | Compiles the backend using Java 21 and runs automated tests (JUnit) through `mvn verify` | Maven |
| Frontend Build | Installs dependencies using `npm ci` and builds the frontend (React + Vite) | npm/Vite |
| Docker Build Check | Verifies that the application images build correctly using `docker compose build` | Docker |

**Blocking Rule**

Through GitHub Branch Protection Rules, `main` must be configured so that a Pull Request cannot be merged until:

1. All pipeline checks are ✅ green.
2. At least 1 peer-review approval exists.

Peer-review approval is already configured. After the pipeline PR is merged, the repository owner must add `Backend - Build and test`, `Frontend - Build`, and `Docker - Build images` as required checks, since this change requires administrative permissions.

**Rationale:** GitHub Actions was selected because it is natively integrated with the repository —without requiring an external service such as Jenkins or CircleCI—, it is free for repositories of this size, and it makes it easy to define required checks that directly integrate with the Branch Protection Rules configured for GitHub Flow.

### Security and Vulnerability Analysis Tools

Since the current prototype has known and documented security limitations, the team incorporates two security analysis tools that are natively integrated with GitHub:

| Tool | What it analyzes | Frequency |
|---|---|---|
| **Dependabot** | Versions and known vulnerabilities (CVEs) in Maven/npm dependencies | Weekly version review; security alerts when GitHub detects a vulnerable dependency |
| **CodeQL** | Static security analysis of source code, including SQL injection, XSS, insecure credential handling, etc. | On every Pull Request targeting `main` |

### Rationale

These tools were selected because:

- They are natively integrated with GitHub, require no additional cost, and do not require configuring an external service such as SonarQube or Snyk.
- Dependabot performs weekly updates through `.github/dependabot.yml`. Security updates also depend on Dependabot Alerts and Dependabot Security Updates being enabled in the repository settings.
- CodeQL detects insecure code patterns directly in Pull Requests, complementing —but not replacing— the technical tasks already planned by the team.
- They introduce minimal operational friction because the results appear directly in GitHub as alerts or checks, similar to the CI pipeline already configured.

### Evidence
<p align="center"><img width="348" height="664" alt="image" src="https://github.com/user-attachments/assets/5b1324ca-7d66-4e4f-9d51-ac34197b5084" />
