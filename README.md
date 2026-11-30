# UniRide-University-transportation-management-system

# UniRide | University Transportation Management System

**Software Engineering Team Project — Damietta University**

UniRide is a role-based university transportation management system designed to simplify campus transportation, improve communication, reduce overcrowding, and help transportation staff manage resources based on student demand.

## Project Overview

Traditional university transportation systems often rely on manual communication, making it difficult for students to check bus schedules, seat availability, and trip status.

UniRide brings students, drivers, transportation staff, and system administrators together through a centralized web application.

Unlike traditional transportation applications, UniRide introduces a demand-driven approach where students can request additional buses when scheduled departures reach full capacity.

## Key Features

### Student
- Browse routes, stops, and schedules.
- Check seat availability.
- Reserve and cancel seats.
- View reservation history.
- Request additional buses.
- Track and withdraw pending requests.
- Receive notifications and service updates.
- Submit complaints and suggestions.

### Transportation Staff
- Manage routes, schedules, buses, and drivers.
- Monitor bus capacity and active trips.
- Review additional-bus requests.
- Approve requests and select bus capacity.
- Coordinate bus assignments and additional departures.
- Manage complaints and announcements.
- Generate transportation reports.

### Driver
- View assigned trips and route stops.
- View passenger manifests.
- Start and end trips.
- Update trip progress.
- Report delays, breakdowns, and incidents.

### System Administrator
- Manage user accounts.
- Assign roles and permissions.
- Manage system settings.
- Monitor system activity and reports.

## Additional-Bus Request Workflow

1. A student checks the availability of a scheduled trip.
2. If the bus is full, the student submits an additional-bus request.
3. The system groups requests for the same departure.
4. Transportation staff review student demand.
5. Staff select an appropriate bus capacity: 24 or 55 seats.
6. An additional departure is created following approval.
7. Students are informed and can reserve available seats.

The proposed production workflow also includes request rejection, postponement, resource validation, and dispatch coordination.

## Software Development Life Cycle

UniRide follows an **Agile/Incremental development model**, allowing the system to evolve through iterations and accommodate changing requirements.

| Phase | Activities |
|---|---|
| Planning | Problem definition, objectives, and feasibility study |
| Requirements Analysis | Functional and non-functional requirements |
| System Analysis | Actor-goal analysis, use cases, and data flow modeling |
| System Design | UML diagrams, ERD, architecture, and UI/UX |
| Development | Interactive web application prototype |
| Testing | Functional test cases and workflow validation |
| Evaluation | Simulated transportation performance analysis |
| Deployment & Maintenance | Prototype hosting and future enhancements |

[View the complete SDLC Plan](SDLC_Plan.md)

## Requirements Engineering

The system specification includes:

- 67 Functional Requirements
- 29 Non-Functional Requirements
- 4 Main Actors
- 36 Main Use Cases
- 21 Sequence Diagrams

### Non-Functional Requirements

| Category | Quality Attributes |
|---|---|
| Operational | Usability, Reliability, Availability, Maintainability, Compatibility |
| Performance | Response Time, Scalability, Concurrent Access |
| Security | Authentication, Authorization, Data Confidentiality, Data Integrity |
| Cultural & Political | Arabic and English support, Localization, Institutional Compliance |

## System Analysis & Design

The project includes:

- Actor-Goal Table
- Casual Use Cases
- Fully Dressed Use Cases
- Use Case Diagram
- Context Diagram
- Data Flow Diagram (DFD)
- Entity Relationship Diagram (ERD)
- Activity Diagrams
- Sequence Diagrams
- Class Diagram
- System Architecture
- User Flow Diagram
- UI Wireframes and Prototype

[Download All System Diagrams](UniRide_Diagrams.zip)

### Entity Relationship Diagram

![UniRide ERD](UniRide_ERD.svg)

## System Architecture

The proposed system follows a layered client-server architecture separating:

- Presentation Layer
- Application Layer
- Business Logic Layer
- Data and Infrastructure Layer

The architecture is designed to support future backend integration, relational database management, GPS tracking, and notification services.

## Data Analysis & System Evaluation

A simulated before-and-after dataset was developed to evaluate the potential impact of UniRide on university transportation.

The analysis focuses on:

- Student waiting and commuting time
- Transportation efficiency
- Bus occupancy and seat utilization
- Additional-bus requests
- Academic attendance
- Student wellbeing
- Complaint and incident resolution
- Notification performance

The results were visualized through interactive Power BI dashboards.

### Power BI Dashboards

![Dashboard 1](Dashboard1.jpeg)

![Dashboard 2](Dashboard2.jpeg)

![Dashboard 3](Dashboard3.jpeg)

![Dashboard 4](Dashboard4.jpeg)

![Dashboard 5](Dashboard5.jpeg)

**Note:** The evaluation represents a simulated scenario and projected outcomes rather than results measured after a real-world deployment.

## Agile Project Management

Jira was used to organize and manage project requirements through:

- Epics
- User Stories
- Acceptance Criteria
- Product Backlog
- Sprint Planning
- Task Prioritization
- Progress Tracking

The incremental approach helped the team accommodate new requirements related to seat reservations, bus capacity, and additional-bus requests.

## Technologies & Tools

| Area | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Prototype Data Storage | Browser Local Storage |
| System Modeling | UML, Visual Paradigm |
| Database Design | ERD |
| UI/UX Design | Figma |
| Project Management | Jira, Agile, Scrum |
| Data Analysis & Visualization | Microsoft Power BI, Excel |
| Version Control | GitHub |
| Documentation | Microsoft Word |

## User Interface

UniRide provides a responsive interface supporting:

- Dedicated role-based dashboards
- Arabic and English languages
- RTL and LTR layouts
- Desktop and mobile devices
- Clear navigation and status indicators

## Getting Started

1. Download or clone this repository.
2. Locate the `UniRide.html` file.
3. Open it in a modern web browser.

No additional installation is required to run the current standalone prototype.

[Download Website Prototype](UniRide.html)

## Implementation Status

The current version is an interactive front-end prototype using browser-local data to demonstrate core transportation workflows.

Production-level authentication, database integration, real-time GPS tracking, resource validation, and backend services remain part of the proposed system and future development.

## Future Work

- Backend and relational database integration
- Real-time GPS tracking
- Machine learning-based delay prediction
- AI-based complaint classification
- AI virtual transportation assistant
- QR-code boarding
- Online payments and digital passes
- Native mobile application
- University information system integration

## My Contribution

- Problem definition and project objectives
- Requirements engineering
- Functional and non-functional requirements specification
- Additional-bus request workflow design
- Software engineering documentation
- Documentation integration and formatting

## Project Information

**University:** Damietta University

**Faculty:** Computers and Artificial Intelligence

**Course:** Software Engineering

**Academic Year:** 2026/2027

**Development Methodology:** Agile/Incremental

**Project Type:** Academic Team Project
