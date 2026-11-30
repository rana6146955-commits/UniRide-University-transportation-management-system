
# UniRide — University Transportation Management System

> Know your route. Reserve your seat. Get there on time.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_UniRide-16877B?style=for-the-badge)](https://rana6146955-commits.github.io/UniRide-University-transportation-management-system/UniRide.html)
[![Figma](https://img.shields.io/badge/Figma-Explore_Prototype-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1)
[![SDLC](https://img.shields.io/badge/SDLC-Development_Plan-173447?style=for-the-badge)](SDLC_Plan.md)
[![Presentation](https://img.shields.io/badge/Presentation-PowerPoint-B7472A?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](UniRide%20%E2%80%94%20Software%20Engineering%20Project.pptx)
[![Documentation](https://img.shields.io/badge/Documentation-Full_Report-173447?style=for-the-badge)](UniRide_Documentation.pdf)

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Agile](https://img.shields.io/badge/Methodology-Agile%20%2F%20Incremental-16877B?style=flat-square)

## Overview

UniRide is a bilingual, role-based university transportation management system developed as a **Software Engineering team project at Damietta University**.

The project addresses common university transportation challenges, including overcrowded buses, uncertain schedules, limited information about seat availability, and fragmented communication between students, drivers, and transportation staff.

UniRide combines route browsing, seat reservations, capacity management, additional-bus requests, trip monitoring, and transportation operations in one centralized platform.

The project brings together Software Engineering, UI/UX Design, Relational Data Modeling, Data Analytics, and Business Intelligence.

## Project Resources

| Resource | Link |
|---|---|
| Live Website | [Launch UniRide](https://rana6146955-commits.github.io/UniRide-University-transportation-management-system/UniRide.html) |
| Project Documentation | [View Full Software Engineering Report](UniRide_Documentation.pdf) |
| Website Source Code | [View HTML](UniRide.html) |
| UI/UX Design | [Explore Figma Prototype](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1) |
| Application Screenshots | [View Screenshots](screenshots/) |
| SDLC Plan | [View Development Plan](SDLC_Plan.md) |
| Final Presentation | [Download PowerPoint](UniRide%20%E2%80%94%20Software%20Engineering%20Project.pptx) |
| System Diagrams | [Browse All Diagrams](diagrams/) |
| Diagrams Archive | [Download ZIP](UniRide_Diagrams.zip) |
| Database Design | [View ERD](UniRide_ERD.svg) |
| Evaluation Dataset | [Download Excel Dataset](UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx) |
| Power BI Dashboards | [View Dashboards](#power-bi-dashboards) |

## Project at a Glance

| Functional Requirements | Non-Functional Requirements | User Roles | Main Use Cases | Sequence Diagrams |
|:---:|:---:|:---:|:---:|:---:|
| 67 | 29 | 4 | 36 | 21 |

---

## Application Preview

### Landing Page

![UniRide Landing Page](screenshots/Landing_Page.png)

### Role-Based Dashboards

| Student Dashboard | Driver Dashboard |
|---|---|
| ![Student Dashboard](screenshots/Student_Dashboard.png) | ![Driver Dashboard](screenshots/Driver_Dashboard.png) |

| Transportation Staff | System Administrator |
|---|---|
| ![Staff Dashboard](screenshots/Staff_Dashboard.png) | ![Admin Dashboard](screenshots/Admin_Dashboard.png) |

### Seat Reservation & Additional-Bus Management

| Student Reservations | Additional-Bus Management |
|---|---|
| ![Seat Reservation](screenshots/Seat_Reservation.png) | ![Additional Bus Management](screenshots/Additional_Bus_Management.png) |

<details>
<summary><b>Explore More Application Screens</b></summary>

### Login Page

![Login Page](screenshots/Login_Page.png)

### Route Exploration

![Explore Routes](screenshots/Explore_Routes.png)

### Route Map & Stops

![Route Map](screenshots/Route_Map.png)

### Reservation Management

![Reservation Confirmed](screenshots/Reservation_Confirmed.png)

### Incident Reporting

![Report Incident](screenshots/Report_Incident.png)

### Transportation Reports

![Transportation Reports](screenshots/Transportation_Reports.png)

### Roles & Permissions

![Roles and Permissions](screenshots/Roles_and_Permissions.png)

### Arabic Interface

![Arabic Dashboard](screenshots/Arabic_Dashboard.png)

</details>

[Explore the Complete Figma Design & Prototype](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1)

---

## Problem Statement

University transportation often depends on manual communication and disconnected sources of information. Students may not know whether seats are available, when a bus will depart, or what alternatives exist when a bus is full.

Transportation staff also need an organized way to monitor demand, manage vehicle capacity, coordinate drivers, and respond to operational issues.

These challenges can contribute to overcrowding, longer waiting times, inefficient resource allocation, and disruptions to students' academic schedules.

UniRide was designed to address these challenges through a unified platform that connects student needs with transportation operations.

## Project Objectives

- Centralize university transportation services.
- Simplify route browsing and seat reservations.
- Reduce uncertainty regarding bus capacity and schedules.
- Support demand-driven additional-bus allocation.
- Improve coordination between students, drivers, and transportation staff.
- Improve transportation resource management.
- Provide role-based access to transportation services.
- Support Arabic and English interfaces.
- Evaluate the potential impact of improved transportation management through data analysis.

---

## Key Features

### Student

- Browse university routes, stops, and schedules.
- Search and filter routes by university, governorate, or pickup area.
- Check seat availability and bus capacity.
- Reserve and cancel seats.
- View current reservations and reservation history.
- Request an additional bus when a departure is full.
- Track and withdraw pending additional-bus requests.
- View route maps and trip status.
- Receive notifications and service updates.
- Submit complaints and suggestions.
- Track complaint status and staff responses.
- Manage profile and interface preferences.

### Transportation Staff

- Manage routes, stops, and schedules.
- Manage buses and driver records.
- Assign buses and drivers to trips.
- Monitor bus occupancy and active trips.
- Review aggregated additional-bus requests.
- Approve additional-bus requests and select bus capacity.
- Reject or postpone requests when resources are unavailable.
- Coordinate additional departures and dispatch.
- Manage announcements and student complaints.
- Monitor reported delays and incidents.
- Generate transportation reports.

### Driver

- View assigned trips and departure schedules.
- View route stops and passenger manifests.
- Start and end assigned trips.
- Update trip status and progress.
- Report delays and vehicle problems.
- Report transportation incidents.
- Manage availability.
- Receive operational notifications.

### System Administrator

- Manage user accounts.
- Assign and manage user roles and permissions.
- Configure system settings.
- Monitor system activity.
- View administrative and operational reports.
- Manage access policies.
- Manage backup and recovery procedures.

> These features describe the overall system specification. The current prototype demonstrates selected workflows, while production-level functionality remains part of future development.

---

## Demand-Driven Transportation

One of UniRide's main features is the ability to request additional transportation when a scheduled bus reaches full capacity.

Instead of simply preventing further reservations, the system allows students to submit additional-bus requests. Transportation staff can review the number of requesting students and determine whether more capacity is needed.

The proposed workflow includes request approval, rejection or postponement, capacity selection, bus and driver assignment, dispatch coordination, and additional-departure publication.

### Additional-Bus Request Workflow

```mermaid
flowchart TD
    A[Student selects a trip] --> B{Seats available?}
    B -->|Yes| C[Reserve seat]
    B -->|No| D[Request additional bus]
    D --> E[Group student requests]
    E --> F[Staff review demand]
    F --> G{Approve request?}
    G -->|Yes| H[Select 24 or 55-seat bus]
    G -->|No| I[Reject or postpone]
    H --> J[Assign bus and driver]
    J --> K[Publish additional departure]
    K --> L[Notify students]
    L --> C
    I --> M[Notify requesting students]
```

### Business Rules

- Reservations must not exceed available bus capacity.
- Duplicate reservations must be prevented.
- Additional-bus requests are grouped by scheduled departure.
- Duplicate pending requests from the same student must be prevented.
- Students can withdraw requests while they are pending.
- Bus and driver availability must be validated before assignment.
- Approval of an additional-bus request does not automatically reserve a seat.
- Students must reserve an available seat on the newly published departure.

---

## Software Development Life Cycle

UniRide follows an **Agile/Incremental development model**, allowing requirements and functionality to evolve throughout the project.

The project is divided into smaller increments, with requirements analysis, system design, development, testing, and review performed iteratively.

```mermaid
flowchart LR
    A[Planning] --> B[Requirements]
    B --> C[Design]
    C --> D[Development]
    D --> E[Testing]
    E --> F[Review]
    F --> B
    F --> G[Release]
    G --> H[Maintenance]
    H --> B
```

| Phase | Main Activities |
|---|---|
| Planning & Feasibility | Problem definition, project objectives, scope, and feasibility |
| Requirements Analysis | Functional and non-functional requirements, actors, and use cases |
| System Analysis | Actor-goal analysis, system boundaries, and data flows |
| System Design | UML diagrams, ERD, architecture, and UI/UX design |
| Development | Incremental development of the interactive prototype |
| Testing & Evaluation | Planned workflow validation, defect identification, and simulated evaluation |
| Deployment | Prototype hosting and project delivery |
| Maintenance | Bug fixes, improvements, and future system integration |

The SDLC plan also includes proposed sprint schedules, risk management, requirement change management, and project deliverables.

[View the Complete SDLC Plan](SDLC_Plan.md)

## Agile Project Management

Jira was used to organize project requirements and development activities.

The project management approach includes:

- Epics
- User Stories
- Acceptance Criteria
- Product Backlog
- Sprint Planning
- Story Point Estimation
- Task Prioritization
- Progress Tracking

The requirements evolved during the project to accommodate seat reservations, capacity monitoring, and additional-bus request workflows.

The incremental approach allows new requirements to be incorporated while updating the corresponding system models, documentation, and development priorities.

---

## System Analysis & Design

The project includes software engineering models describing the system's structure, behavior, data, and interactions.

| Model | Purpose |
|---|---|
| Actor-Goal Table | Identifies system actors and their objectives |
| Casual Use Cases | Describes user interactions at a high level |
| Fully Dressed Use Cases | Provides detailed interaction scenarios and alternative flows |
| Use Case Diagram | Represents actors and system functionality |
| Context Diagram | Defines system boundaries and external interactions |
| Data Flow Diagram | Represents system processes and data movement |
| Entity Relationship Diagram | Defines database entities and relationships |
| Activity Diagrams | Models business processes and workflows |
| Sequence Diagrams | Represents interactions between system components |
| Class Diagram | Defines the object-oriented system structure |
| System Architecture | Describes the proposed technical organization |
| User Flow Diagram | Represents navigation and user journeys |
| UI Wireframes | Describes interface structure and layout |

[Browse All System Diagrams](diagrams/) · [Download All Diagrams as ZIP](UniRide_Diagrams.zip)

### Use Case Diagram

The Use Case Diagram represents the interactions between the four main actors and the system's functional requirements.

![UniRide Use Case Diagram](diagrams/Use_Case_Diagram.png)

### Entity Relationship Diagram (ERD)

The ERD represents the proposed relational database structure supporting university transportation operations, including students, drivers, buses, routes, trips, reservations, and additional-bus requests.

![UniRide Entity Relationship Diagram](UniRide_ERD.svg)

### System Architecture

The proposed system follows a layered client-server architecture that separates presentation, application coordination, business rules, and data management.

![UniRide System Architecture](diagrams/System_Architecture.png)

The architecture is designed to support future backend integration, relational database management, GPS tracking, and notification services.

The current HTML prototype demonstrates selected system workflows using browser-local data rather than a deployed backend database.

### Additional System Models

<details>
<summary><b>Context Diagram</b></summary>

The Context Diagram defines the system boundaries and interactions with external actors.

![Context Diagram](diagrams/Context_Diagram.png)

</details>

<details>
<summary><b>Data Flow Diagram (DFD)</b></summary>

The DFD represents how information moves between system processes, actors, and data stores.

![Data Flow Diagram](diagrams/DFD_Level_0.png)

</details>

<details>
<summary><b>Class Diagram</b></summary>

The Class Diagram represents the object-oriented structure of UniRide, including classes, attributes, operations, and relationships.

![Class Diagram](diagrams/Class_Diagram.png)

</details>

<details>
<summary><b>User Flow Diagram</b></summary>

The User Flow Diagram represents navigation and interactions across the different role-based interfaces.

![User Flow](diagrams/User_Flow.png)

</details>

<details>
<summary><b>Activity Diagrams — Four Main Actors</b></summary>

### Student Activity Diagram

![Student Activity Diagram](diagrams/Activity_Diagrams/Student.png)

### Transportation Staff Activity Diagram

![Staff Activity Diagram](diagrams/Activity_Diagrams/Transportation_Staff.png)

### Driver Activity Diagram

![Driver Activity Diagram](diagrams/Activity_Diagrams/Driver.png)

### System Administrator Activity Diagram

![Administrator Activity Diagram](diagrams/Activity_Diagrams/Administrator.png)

</details>

<details>
<summary><b>Sequence Diagrams — 21 Interaction Models</b></summary>

The sequence diagrams describe interactions between users and system components during major transportation workflows.

| Use Case | Diagram |
|---|---|
| UC01 | [Login](diagrams/Sequence_Diagrams/UC01_Login.png) |
| UC06 | [View Trip Status](diagrams/Sequence_Diagrams/UC06_View_Trip_Status.png) |
| UC07 | [View Live Location & ETA](diagrams/Sequence_Diagrams/UC07_View_Live_Location_ETA.png) |
| UC10 | [Submit Complaints & Suggestions](diagrams/Sequence_Diagrams/UC10_Submit_Complaints_Suggestions.png) |
| UC11 | [Reserve Seat](diagrams/Sequence_Diagrams/UC11_Reserve_Seat.png) |
| UC12 | [Cancel Reservation](diagrams/Sequence_Diagrams/UC12_Cancel_Reservation.png) |
| UC13 | [Request Additional Bus](diagrams/Sequence_Diagrams/UC13_Request_Additional_Bus.png) |
| UC15 | [Manage Bus Schedules](diagrams/Sequence_Diagrams/UC15_Manage_Bus_Schedules.png) |
| UC17 | [Assign Buses & Drivers](diagrams/Sequence_Diagrams/UC17_Assign_Buses_Drivers.png) |
| UC18 | [Monitor Active Trips](diagrams/Sequence_Diagrams/UC18_Monitor_Active_Trips.png) |
| UC21 | [Handle Student Complaints](diagrams/Sequence_Diagrams/UC21_Handle_Student_Complaints.png) |
| UC23 | [Monitor Capacity](diagrams/Sequence_Diagrams/UC23_Monitor_Capacity.png) |
| UC24 | [Review Additional-Bus Requests](diagrams/Sequence_Diagrams/UC24_Review_Additional_Bus_Requests.png) |
| UC25 | [Approve Additional Bus](diagrams/Sequence_Diagrams/UC25_Approve_Additional_Bus.png) |
| UC26 | [View Assigned Trips](diagrams/Sequence_Diagrams/UC26_View_Assigned_Trips.png) |
| UC27 | [Start Trip](diagrams/Sequence_Diagrams/UC27_Start_Trip.png) |
| UC28 | [End Trip](diagrams/Sequence_Diagrams/UC28_End_Trip.png) |
| UC30 | [Report Delays](diagrams/Sequence_Diagrams/UC30_Report_Delays.png) |
| UC31 | [Report Vehicle Problems & Incidents](diagrams/Sequence_Diagrams/UC31_Report_Vehicle_Problems_Incidents.png) |
| UC32 | [Manage User Accounts](diagrams/Sequence_Diagrams/UC32_Manage_User_Accounts.png) |
| UC35 | [View System Activity & Reports](diagrams/Sequence_Diagrams/UC35_View_System_Activity_Reports.png) |

### Seat Reservation Sequence

![Reserve Seat Sequence Diagram](diagrams/Sequence_Diagrams/UC11_Reserve_Seat.png)

### Additional-Bus Request Sequence

![Additional Bus Request Sequence Diagram](diagrams/Sequence_Diagrams/UC13_Request_Additional_Bus.png)

### Additional-Bus Approval Sequence

![Additional Bus Approval Sequence Diagram](diagrams/Sequence_Diagrams/UC25_Approve_Additional_Bus.png)

[Explore All Sequence Diagrams](diagrams/Sequence_Diagrams/)

</details>

---

## Requirements Engineering

The system specification includes 67 functional requirements organized according to the responsibilities of the four main actors and 29 non-functional requirements defining system quality and operational constraints.

### Functional Requirements

| Category | Requirements |
|---|---:|
| Student | 22 |
| Transportation Staff | 23 |
| Driver | 13 |
| System Administrator | 9 |
| **Total** | **67** |

### Non-Functional Requirements

| Category | Quality Attributes |
|---|---|
| Operational | Usability, Reliability, Availability, Maintainability, Compatibility, Accessibility, Recoverability |
| Performance | Response Time, Scalability, Concurrent Access, Processing Speed, Resource Efficiency |
| Security | Authentication, Authorization, Password Protection, Data Confidentiality, Data Integrity, Secure Communication, Auditability |
| Cultural & Political | Arabic and English Support, Localization, Cultural Suitability, Institutional Compliance, Legal Compliance, Fairness |

### Core Quality Attributes

| Attribute | Description |
|---|---|
| Performance | Efficient processing and responsive user interactions |
| Security | Protection of accounts, permissions, and sensitive data |
| Usability | Clear and intuitive interfaces |
| Reliability | Consistent and accurate transportation information |
| Availability | Access during university transportation operating periods |
| Maintainability | Modular structure supporting updates and improvements |
| Scalability | Support for future growth in users, routes, and trips |
| Compatibility | Support for modern browsers and different devices |

These attributes represent proposed system requirements rather than verified production performance or security results.

---

## UI/UX Design

The UniRide interface was designed around the responsibilities and needs of four different user roles.

The design focuses on:

- Responsive web interfaces
- Role-specific dashboards
- Arabic and English support
- RTL and LTR layouts
- Light and dark appearance preferences
- Consistent navigation
- Readable status indicators
- Clear actions and confirmation messages
- Connected user workflows

The Figma prototype demonstrates interactions across student, driver, transportation staff, and administrator workspaces.

[View the Complete Figma Design & Prototype](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1)

---

## Datasets

UniRide uses two separate structured Excel datasets for application prototyping and simulated system evaluation.

| Dataset | Purpose | Availability |
|---|---|---|
| University Transportation Dataset | Application data and transportation operations | Not included due to file size |
| Scheduled Bus Evaluation Dataset | Before-and-after simulation and Power BI analysis | [Download XLSX](UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx) |

### 1. University Transportation Dataset

The main application dataset represents university transportation operations across Egypt and provides the data foundation for the UniRide prototype.

**Dataset filename:** `Uni_Ride_Egypt_Dataset.xlsx`

| Entity | Records |
|---|---:|
| Students | 3,000 |
| Universities | 45 |
| Drivers | 500 |
| Vehicles | 500 |
| University Routes | 200 |
| Trips | 20,962 |
| Trip Requests | 21,567 |
| Locations | 1,910 |
| Notifications | 148,718 |
| Support Tickets | 295 |

<details>
<summary><b>Dataset Structure & Documentation</b></summary>

The workbook includes transportation records related to:

- Students and universities
- Drivers and vehicles
- Routes and geographical locations
- Trips and trip requests
- Driver availability and assignments
- Notifications and support tickets
- Student surveys and academic metrics
- Ratings and payments

Supporting documentation includes:

- Data dictionary
- Primary and foreign key definitions
- Entity relationships
- Data quality checks
- Project guide

The dataset covers broader transportation scenarios, including some that extend beyond the current scheduled-bus application prototype.

</details>

> The complete application dataset is not included in this GitHub repository due to its file size.

### 2. Scheduled Bus Evaluation Dataset

This dataset was developed to evaluate the potential impact of UniRide through simulated before-and-after transportation scenarios.

It supports relational data modeling, KPI calculations, and Power BI dashboard development.

**Dataset filename:** `UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx`

| Entity | Records |
|---|---:|
| Students | 3,000 |
| Universities | 45 |
| Bus Routes | 45 |
| Bus Stops | 135 |
| University Buses | 90 |
| Scheduled Bus Trips | 3,240 |
| Seat Reservations | 126,625 |
| Additional-Bus Requests | 1,100 |
| Student Impact Records | 3,600 |
| Trip Events | 6,480 |
| Incidents | 500 |
| Complaints | 900 |
| Notifications | 6,000 |

<details>
<summary><b>Data Preparation & Modeling</b></summary>

The evaluation workbook includes:

- Structured relational tables
- Primary and foreign key relationships
- Before-and-after scenarios
- Calendar dimension
- KPI summaries
- Data dictionary
- Data quality validation
- Power BI model guide

The structured data supports analysis across students, trips, routes, reservations, incidents, complaints, and transportation demand.

</details>

[Download Scheduled Bus Evaluation Dataset](UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx)

---

## Data Analytics & System Evaluation

A simulated before-and-after evaluation was conducted to investigate the potential benefits of implementing UniRide.

The evaluation combines transportation data modeling, KPI analysis, and interactive data visualization using Microsoft Power BI.

### Analysis Areas

| Area | Analytical Focus |
|---|---|
| Transportation Efficiency | Waiting times, commuting times, and service performance |
| Capacity Management | Bus occupancy, seat utilization, and reservation demand |
| Service Reliability | Delays, cancellations, and trip completion |
| Additional-Bus Management | Excess demand and additional capacity requests |
| Student Impact | Attendance, commuting experience, and wellbeing |
| Operational Support | Complaint handling and incident resolution |
| Communication | Transportation notifications and service updates |

### Data Analytics Workflow

```mermaid
flowchart LR
    A[Excel Evaluation Dataset] --> B[Data Preparation]
    B --> C[Data Quality Validation]
    C --> D[Relational Data Model]
    D --> E[KPI Calculations]
    E --> F[Power BI Dashboards]
    F --> G[Projected Insights]
```

### Power BI Dashboards

The following dashboards present the results of the simulated system evaluation.

![UniRide Power BI Dashboard 1](Dashboard1.jpeg)

<details>
<summary><b>View Dashboard 2</b></summary>

![UniRide Power BI Dashboard 2](Dashboard2.jpeg)

</details>

<details>
<summary><b>View Dashboard 3</b></summary>

![UniRide Power BI Dashboard 3](Dashboard3.jpeg)

</details>

<details>
<summary><b>View Dashboard 4</b></summary>

![UniRide Power BI Dashboard 4](Dashboard4.jpeg)

</details>

<details>
<summary><b>View Dashboard 5</b></summary>

![UniRide Power BI Dashboard 5](Dashboard5.jpeg)

</details>

> **Evaluation Note:** The results are based on simulated data and represent projected outcomes. They are not measurements collected following an actual university-wide deployment and should not be interpreted as evidence of a verified causal impact on student academic performance.

---

## Technologies & Tools

| Area | Tools & Technologies |
|---|---|
| Frontend Development | HTML5, CSS3, JavaScript |
| Prototype Data Storage | Browser Local Storage |
| UI/UX Design | Figma |
| System Modeling | UML, Visual Paradigm, Mermaid |
| Database Design | ERD, Relational Data Modeling |
| Data Preparation | Microsoft Excel |
| Data Documentation | Data Dictionary, Data Quality Checks |
| Business Intelligence | Microsoft Power BI |
| Data Analysis | KPI Analysis, Before-and-After Simulation |
| Project Management | Jira, Agile, Scrum |
| Development Lifecycle | Agile / Incremental SDLC |
| Version Control & Hosting | GitHub, GitHub Pages |
| Documentation | Microsoft Word |
| Presentation | Canva, Microsoft PowerPoint |

---

## Project Documentation

The complete Software Engineering report documents the analysis, planning, design, and specification of the UniRide system.

The documentation covers the project's problem definition, objectives, proposed solution, requirements engineering, system modeling, database design, architecture, project management, and interface design.

The report was developed collaboratively as part of the Software Engineering team project at Damietta University.

[View Complete Project Documentation (PDF)](UniRide_Documentation.pdf)

---

## Project Presentation

The final Software Engineering presentation summarizes the UniRide project, covering:

- Project abstract and introduction
- Problem definition and project objectives
- Related work and feasibility
- Proposed solution
- Functional and non-functional requirements
- System analysis and UML modeling
- Database design
- Agile project management
- System architecture
- UI/UX design and prototype
- Data analytics and simulated system evaluation
- Conclusion and future work

The presentation was developed collaboratively as part of the team's final academic project.

[![Download Presentation](https://img.shields.io/badge/Download-Final_Presentation-B7472A?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)](UniRide%20%E2%80%94%20Software%20Engineering%20Project.pptx)

---

## Getting Started

### Run Online

Access the hosted prototype through GitHub Pages:

[Launch UniRide Website](https://rana6146955-commits.github.io/UniRide-University-transportation-management-system/UniRide.html)

### Run Locally

Clone the repository:

```bash
git clone https://github.com/rana6146955-commits/UniRide-University-transportation-management-system.git
```

Navigate to the project folder:

```bash
cd UniRide-University-transportation-management-system
```

Open `UniRide.html` in a modern web browser.

No additional installation is required for the standalone HTML prototype.

Use the demonstration account options available on the login page to explore the different role-based workspaces.

---

## Repository Structure

```text
UniRide/
│
├── README.md
├── UniRide.html
├── SDLC_Plan.md
├── UniRide_ERD.svg
├── UniRide_Diagrams.zip
├── UniRide — Software Engineering Project.pptx
├── UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx
│
├── Dashboard1.jpeg
├── Dashboard2.jpeg
├── Dashboard3.jpeg
├── Dashboard4.jpeg
├── Dashboard5.jpeg
│
├── diagrams/
│   ├── Use_Case_Diagram.png
│   ├── Context_Diagram.png
│   ├── DFD_Level_0.png
│   ├── ERD.png
│   ├── Class_Diagram.png
│   ├── System_Architecture.png
│   ├── User_Flow.png
│   │
│   ├── Activity_Diagrams/
│   │   ├── Student.png
│   │   ├── Driver.png
│   │   ├── Transportation_Staff.png
│   │   └── Administrator.png
│   │
│   └── Sequence_Diagrams/
│       └── 21 sequence diagram images
│
└── screenshots/
    ├── Landing_Page.png
    ├── Login_Page.png
    ├── Student_Dashboard.png
    ├── Driver_Dashboard.png
    ├── Staff_Dashboard.png
    ├── Admin_Dashboard.png
    ├── Explore_Routes.png
    ├── Route_Map.png
    ├── Seat_Reservation.png
    ├── Reservation_Confirmed.png
    ├── Additional_Bus_Management.png
    ├── Report_Incident.png
    ├── Transportation_Reports.png
    ├── Roles_and_Permissions.png
    └── Arabic_Dashboard.png
```

---

## Implementation Status

UniRide is currently an interactive front-end prototype demonstrating the main university transportation workflows using browser-local data.

### Current Prototype

- Role-based workspaces
- Route and schedule browsing
- Seat reservation and cancellation
- Bus capacity visualization
- Additional-bus request submission and withdrawal
- Grouped student demand
- Additional-bus approval and departure creation
- Driver trip status updates
- Notification and support interfaces
- Arabic and English interfaces

### Proposed Production System

- Backend and relational database integration
- Production-level authentication and authorization
- Additional-bus rejection and postponement
- Conflict-free bus and driver assignment
- Physical bus dispatch coordination
- Real-time GPS integration
- Secure communication and centralized data storage
- Automated notification delivery
- Production security, performance, and reliability testing

The current prototype is intended for academic demonstration and system validation rather than production transportation operations.

---

## Future Enhancements

- Backend development and relational database integration
- Real-time GPS bus tracking
- Machine learning-based delay prediction
- Predictive transportation demand analysis
- AI-based complaint classification
- AI-powered virtual transportation assistant
- QR-code boarding and attendance verification
- Digital transportation passes
- Native mobile application
- University information system integration
- Real-world pilot deployment and evaluation

---

## My Contribution

My contribution focused on requirements engineering, project documentation, and the specification of transportation workflows.

- Defined the project problem, scope, and objectives.
- Contributed to the project abstract and introduction.
- Developed and organized functional requirements by user role.
- Specified non-functional and user interface requirements.
- Expanded seat reservation and bus capacity management requirements.
- Defined additional-bus request, approval, assignment, and dispatch workflows.
- Contributed to requirements consistency and system analysis.
- Contributed to software engineering documentation.
- Integrated and formatted the final project report.
- Contributed to the final project presentation.
- Organized the GitHub repository and project portfolio documentation.

## Project Information

| | |
|---|---|
| Project Name | UniRide |
| University | Damietta University |
| Faculty | Computers and Artificial Intelligence |
| Course | Software Engineering |
| Academic Year | 2026/2027 |
| Methodology | Agile / Incremental |
| Project Type | Academic Team Project |
| Application Type | Bilingual Role-Based Web Application |
| Evaluation | Simulated Before-and-After Analysis |

## Acknowledgments

UniRide was developed as a collaborative academic team project at Damietta University.

The project combines contributions in requirements engineering, system analysis, UML modeling, database design, UI/UX design, web prototyping, project management, documentation, and data analytics.

All team members contributed to the development and completion of the academic project according to their assigned responsibilities.

---

<p align="center">
  <b>UniRide</b><br>
  A smarter transport day for everyone.<br><br>
  <a href="https://rana6146955-commits.github.io/UniRide-University-transportation-management-system/UniRide.html">Live Website</a> ·
  <a href="https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1">Figma Prototype</a> ·
  <a href="SDLC_Plan.md">SDLC Plan</a> ·
  <a href="diagrams/">System Diagrams</a> ·
  <a href="UniRide%20%E2%80%94%20Software%20Engineering%20Project.pptx">Presentation</a>
</p>
