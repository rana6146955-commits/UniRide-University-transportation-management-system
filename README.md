
## Datasets

UniRide uses two structured datasets serving different purposes: application prototyping and simulated system evaluation.

### 1. University Transportation Dataset

[Download Application Dataset](Uni_Ride_Egypt_Dataset.xlsx)

The main dataset provides the data foundation for the UniRide application, representing university transportation operations across Egypt.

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

The workbook also includes driver availability, trip assignments, academic metrics, student surveys, ratings, payments, and supporting transportation records.

#### Data Documentation

- Data dictionary
- Entity relationships
- Data quality checks
- Project guide
- Primary and foreign key definitions

The dataset includes broader transportation scenarios, some of which extend beyond the current scheduled-bus prototype.

### 2. Scheduled Bus Evaluation Dataset

[Download Power BI Evaluation Dataset](UniRide_Scheduled_Bus_Evaluation_Enhanced.xlsx)

This dataset was developed for a simulated before-and-after evaluation of the UniRide scheduled-bus system.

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

#### Data Preparation & Modeling

- Structured relational tables
- Primary and foreign key relationships
- Before-and-after KPI summary
- Calendar dimension
- Data dictionary
- Data quality validation
- Power BI model guide

The dataset supports the analysis of transportation efficiency, bus occupancy, reservation demand, service reliability, waiting times, and projected student outcomes.

> Evaluation records represent simulated scenarios rather than observations collected from an actual deployment.
