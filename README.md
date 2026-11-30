
# UniRide — University Transportation Management System
[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_UniRide-16877B?style=for-the-badge)](https://rana6146955-commits.github.io/UniRide-University-transportation-management-system/UniRide.html)

> Know your route. Reserve your seat. Get there on time.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Agile](https://img.shields.io/badge/Methodology-Agile%20%2F%20Incremental-16877B?style=flat-square)

## Overview

UniRide is a bilingual, role-based university transportation management system developed as a Software Engineering team project at Damietta University.

The project addresses overcrowded buses, uncertain schedules, limited seat availability information, and fragmented communication between students and transportation staff.

UniRide brings transportation planning, seat reservations, capacity management, and operational coordination into one centralized platform.

## Project Resources

| Resource | Link |
|---|---|
| Website Prototype | [Source File](UniRide.html) |
| UI/UX Design | [View Figma Design & Prototype](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1) |
| SDLC Plan | [View Development Plan](SDLC_Plan.md) |
| System Diagrams | [Download Diagrams](UniRide_Diagrams.zip) |
| Database Design | [View ERD](UniRide_ERD.svg) |
| Data Analytics | [View Power BI Dashboards](#power-bi-dashboards) |

## Project at a Glance

| Functional Requirements | Non-Functional Requirements | User Roles | Main Use Cases | Sequence Diagrams |
|:---:|:---:|:---:|:---:|:---:|
| 67 | 29 | 4 | 36 | 21 |

## Key Features

| User Role | Main Capabilities |
|---|---|
| Student | Browse routes, check availability, reserve and cancel seats, request additional buses, receive updates and submit complaints. |
| Transportation Staff | Manage routes, schedules, buses and drivers, monitor capacity, review additional-bus requests and manage service operations. |
| Driver | View assigned trips, route stops and passengers, update trip status and report delays or incidents. |
| System Administrator | Manage accounts, roles, permissions, system settings and activity reports. |

## Demand-Driven Transportation

One of UniRide's main features is its additional-bus request workflow.

When a scheduled departure reaches full capacity, students can request another bus. Transportation staff review the aggregated demand and determine whether additional capacity is needed.

The proposed workflow allows staff to approve, reject or postpone requests, select an appropriate bus capacity, assign a bus and driver, and publish an additional departure.

```mermaid
flowchart TD
    A[Student selects a trip] --> B{Seats available?}
    B -->|Yes| C[Reserve seat]
    B -->|No| D[Request additional bus]
    D --> E[Group student requests]
    E --> F[Staff review demand]
    F --> G{Approve request?}
    G -->|Yes| H[Select bus capacity]
    G -->|No| I[Reject or postpone]
    H --> J[Assign bus and driver]
    J --> K[Publish additional departure]
    K --> L[Notify students]
    L --> C
    I --> M[Notify requesting students]
```

## Software Development Life Cycle

UniRide follows an **Agile/Incremental development model**, allowing requirements and functionality to evolve throughout the project.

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
```

The project covers:

- Planning and Feasibility
- Requirements Engineering
- System Analysis
- System Design
- Incremental Development
- Testing and Evaluation
- Deployment and Maintenance Planning

Jira was used to organize Epics, User Stories, the Product Backlog and Sprints.

[View the Complete SDLC Plan](SDLC_Plan.md)

## System Analysis & Design

The system was documented using software engineering models to represent its structure, behavior, data, and user interactions.

| Model | Purpose |
|---|---|
| Use Case Diagram | Actor interactions and system functionality |
| Context Diagram | System boundaries and external interactions |
| Data Flow Diagram | Processes and data movement |
| ERD | Database entities and relationships |
| Activity Diagrams | Business processes and workflows |
| Sequence Diagrams | Interactions between system components |
| Class Diagram | Object-oriented system structure |
| System Architecture | Technical organization of the proposed system |
| User Flow Diagram | Navigation and user journeys |

[Download All System Diagrams](UniRide_Diagrams.zip)

### Entity Relationship Diagram

![UniRide Entity Relationship Diagram](UniRide_ERD.svg)

## Non-Functional Requirements

| Category | Quality Attributes |
|---|---|
| Operational | Usability, Reliability, Availability, Maintainability, Compatibility |
| Performance | Response Time, Scalability, Concurrent Access |
| Security | Authentication, Authorization, Data Protection, Data Integrity |
| Cultural & Political | Arabic and English Support, Localization, Institutional Compliance |

## UI/UX Design

The interface was designed to provide a consistent experience across four user roles.

- Responsive web design
- Dedicated role-based dashboards
- Arabic and English support
- RTL and LTR layouts
- Clear navigation and status indicators
- Interactive prototype

[Explore the Figma Design & Prototype](https://www.figma.com/design/WbcLfucE5s3bcnSBaRmDOa/UniRide-%E2%80%94-Complete-Linked-Prototype?node-id=0-1&t=WQWAVZb92vV5HH2u-1)

## Data Analytics & System Evaluation

A simulated before-and-after dataset was developed to evaluate the potential impact of UniRide on students and transportation operations.

The analysis includes:

- Waiting and commuting times
- Bus occupancy and capacity
- Transportation reliability
- Additional-bus requests
- Student attendance and wellbeing
- Complaint and incident resolution
- Notification performance

### Power BI Dashboards

![UniRide Dashboard 1](Dashboard1.jpeg)

<details>
<summary><b>View Dashboard 2</b></summary>

![UniRide Dashboard 2](Dashboard2.jpeg)

</details>

<details>
<summary><b>View Dashboard 3</b></summary>

![UniRide Dashboard 3](Dashboard3.jpeg)

</details>

<details>
<summary><b>View Dashboard 4</b></summary>

![UniRide Dashboard 4](Dashboard4.jpeg)

</details>

<details>
<summary><b>View Dashboard 5</b></summary>

![UniRide Dashboard 5](Dashboard5.jpeg)

</details>

> The evaluation is based on simulated data and represents projected outcomes, not results measured after a real-world deployment.

## Technologies & Tools

| Area | Tools |
|---|---|
| Frontend Development | HTML, CSS, JavaScript |
| Prototype Data Storage | Browser Local Storage |
| UI/UX Design | Figma |
| System Modeling | UML, Visual Paradigm |
| Database Design | ERD |
| Project Management | Jira, Agile, Scrum |
| Data Analysis | Excel, Power BI |
| Version Control | GitHub |
| Documentation | Microsoft Word |
| Presentation | Canva |

## Getting Started

1. Clone or download the repository.
2. Open the project folder.
3. Open `UniRide.html` in a modern web browser.

No additional installation is required for the standalone prototype.

## Implementation Status

The current version is an interactive front-end prototype using browser-local data to demonstrate the core transportation workflows.

The proposed production system follows a layered client-server architecture. Backend integration, a relational database, production-level authentication, live GPS tracking, full resource validation and dispatch coordination remain areas for further development.

## Future Enhancements

- Backend and database integration
- Real-time GPS tracking
- Machine learning-based delay prediction
- AI-based complaint classification
- AI virtual transportation assistant
- QR-code boarding
- Digital transportation passes
- Native mobile application
- University information system integration

## My Contribution

- Problem definition and project objectives
- Requirements engineering
- Functional and non-functional requirements specification
- Additional-bus workflow specification
- Software engineering documentation
- Documentation integration and formatting

## Project Information

| | |
|---|---|
| University | Damietta University |
| Faculty | Computers and Artificial Intelligence |
| Course | Software Engineering |
| Academic Year | 2026/2027 |
| Methodology | Agile / Incremental |
| Project Type | Academic Team Project |

---

**UniRide — A smarter transport day for everyone.**
