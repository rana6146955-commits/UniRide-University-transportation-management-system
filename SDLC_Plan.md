# UniRide — SDLC Plan

## Development methodology

UniRide follows an Agile/Incremental approach. Requirements, design, implementation and testing are revisited in each iteration. This approach accommodates changes such as the introduction of seat reservations, capacity monitoring and additional-bus requests during the project.

## Lifecycle phases

| Phase | Activities | Deliverables |
|---|---|---|
| Planning and feasibility | Define the problem, scope, objectives, stakeholders and constraints | Project objectives, related work, feasibility study |
| Requirements analysis | Identify actor goals, specify requirements and prioritize the backlog | 67 functional requirements, 29 non-functional requirements, use cases, Jira stories and acceptance criteria |
| System design | Model data, behavior, interactions and architecture; design interfaces | UML diagrams, ERD, DFD, architecture, wireframes and prototype |
| Development | Implement features incrementally and review each increment | HTML, CSS and JavaScript prototype with browser-local data |
| Testing and evaluation | Check workflows, edge cases, usability and compatibility | Test cases, defect records and simulated Power BI evaluation |
| Deployment | Prepare documentation and publish the static demonstration | GitHub repository, GitHub Pages demo and presentation |
| Maintenance | Review feedback, fix defects and prioritize enhancements | Updated backlog, fixes and future releases |

## Proposed sprint plan

| Sprint | Focus | Expected outcomes |
|---|---|---|
| 1 | System foundation | Login, role dashboards, route browsing, schedules and tracking interface |
| 2 | Transportation operations | Driver trips, delay reporting, route management, assignments and administration |
| 3 | Reservations and capacity | Seat booking and cancellation, overbooking prevention, additional-bus requests, approval/rejection and dispatch coordination |
| 4 | Integration and delivery | Workflow testing, bilingual interface checks, documentation, bug fixes and prototype publishing |

The four-sprint schedule is a proposed plan extending the two original Jira sprints, not a claim that all work has been completed.

## Change management

1. Identify and document a new requirement.
2. Assess its impact on scope, data, interfaces and existing workflows.
3. Agree on priority and acceptance criteria.
4. Update Jira, requirements and affected system diagrams.
5. Implement and test the change in an increment.
6. Review results and update documentation.

## Risk management

| Risk | Mitigation |
|---|---|
| Changing requirements | Maintain a prioritized backlog and review affected models |
| Overbooking | Validate capacity and use atomic reservations in production |
| Conflicting assignments | Validate bus and driver availability |
| Unauthorized access | Implement server-side authentication and role-based authorization |
| Unavailable GPS data | Display a clear tracking-unavailable status |
| Data loss | Use version control and planned database backup procedures |
| Limited time | Prioritize core workflows and defer nonessential features |

## Testing and release criteria

Verify login, role restrictions, reservation and cancellation, full-bus requests, staff decisions, driver trip updates, and responsive Arabic/English layouts. Record actual test results separately from expected outcomes. Review requirements and diagrams for consistency before release.

## Implementation scope

The current application is an interactive front-end prototype using browser-local data. The proposed production architecture includes a backend, relational database, secure authentication, live GPS integration, resource validation and notification services. These require further development and verification. Evaluation dashboard figures represent a simulated scenario, not measured deployment outcomes.
