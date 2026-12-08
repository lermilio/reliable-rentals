# Reliable Rentals — Database Management System

University of Miami | CSC423: Database Systems | Fall 2026
## Contributors

- Austin Mason
- Luca Ermilio
- Tijanni Clarke

## Project Overview

Reliable Rentals is a relational database project designed to support a vehicle rental company operating across multiple outlets. The system manages rental locations, vehicles, clients, staff members, and hire agreements. It supports essential business operations such as checking vehicle availability, creating rental agreements, recording vehicle returns, retrieving client rental histories, and identifying staff assigned to an outlet.

The project demonstrates the complete database development process, from conceptual modeling and logical design to a working implementation using Python and embedded SQL with SQLite. Its objectives are to minimize data redundancy, maintain data integrity, and support reliable retrieval and modification of rental information.

## Project Phases

| Phase | Description |
| --- | --- |
| Part 1 — Conceptual Design | Identified five entities, their attributes, candidate and primary keys, four one-to-many relationships, multiplicity constraints, and business assumptions. Produced a conceptual entity-relationship (E-R) diagram. |
| Part 2 — Logical Design | Converted the conceptual model into five relational tables, established foreign and alternate keys, validated the schema against Third Normal Form (3NF), defined integrity constraints, and validated five user transactions. |
| Part 3 — Implementation | Implemented the schema and constraints using Python and SQLite, populated each table with five sample records (25 initial records total), and implemented the five transactions using embedded SQL. The implementation report documents the SQL statements and screenshots of table contents and transaction results. |

## Database Schema

| Table | Primary Key | Foreign Keys | Purpose |
| --- | --- | --- | --- |
| `Outlet` | `outletNumber` | — | Stores rental location and contact information. |
| `Vehicle` | `registrationNumber` | `outletNumber` | Stores vehicle specifications, mileage, daily hire rate, and assigned outlet. |
| `Client` | `clientNumber` | — | Stores client identification, contact information, date of birth, and driving license details. |
| `StaffMember` | `staffNumber` | `outletNumber` | Stores employee information, job title, salary, and assigned outlet. |
| `HireAgreement` | `hireNumber` | `clientNumber`, `registrationNumber` | Stores rental dates, mileage before and after hire, and references to the client and vehicle. |

### Entity Relationships

```mermaid
erDiagram
    Outlet ||--o{ Vehicle : allocates
    Outlet ||--|{ StaffMember : employs
    Client ||--o{ HireAgreement : enters
    Vehicle ||--o{ HireAgreement : appears_in
```

Each vehicle and staff member belongs to exactly one outlet. Each hire agreement references exactly one client and one vehicle. Clients and vehicles may exist before their first rental. An operating outlet must have at least one staff member but may temporarily have no vehicles.

The logical model is normalized to 3NF. Client and vehicle details are retrieved through foreign keys rather than duplicated in hire agreements. The combination of `drivingLicenseNumber` and `licenseState` forms an alternate key for clients.

## Implemented SQL Transactions

| # | Transaction | Operation | Description |
| --- | --- | --- | --- |
| 1 | Retrieve a client's rental history | SELECT | Retrieves rental dates, mileage, vehicle make and model, and daily hire rate for a selected client. |
| 2 | View vehicles available at an outlet | SELECT | Identifies vehicles without conflicting scheduled hire periods at a selected outlet. |
| 3 | Create a new hire agreement | INSERT | Records a rental for an existing client and vehicle, checking client age and scheduling conflicts. |
| 4 | Record the return of a rented vehicle | UPDATE | Records return mileage and updates the vehicle's current mileage within a single transaction. |
| 5 | Retrieve staff assigned to an outlet | SELECT | Retrieves employee names, job titles, contact details, salaries, and outlet information. |

## Data Integrity and Business Rules

- Primary keys uniquely identify records, and foreign keys maintain valid relationships between tables. SQLite foreign key enforcement is explicitly enabled using `PRAGMA foreign_keys = ON`.
- `NOT NULL`, `UNIQUE`, and `CHECK` constraints enforce required attributes, identifier formats, valid calendar dates, and numeric ranges.
- Clients must be at least 21 years old on the rental start date; staff must be at least 18 years old when joining.
- Requested termination dates must follow start dates. The booking transaction checks for overlapping scheduled rentals.
- Return mileage cannot be lower than starting mileage. Mileage after hire remains `NULL` until the vehicle is returned.
- The outlet fax number is optional. The minimum staffing requirement is an application-level business rule represented in the sample data, rather than a database-level constraint.
- Parameterized SQL statements are used to reduce SQL injection risk, and related writes are grouped into transactions to maintain consistency.

Availability is based on scheduled rental dates, not independently verified actual return dates. The schema does not store a separate actual return date or rental status.

## Technologies Used

- **Python 3** — application logic and transaction execution.
- **SQLite** — relational database management and constraint enforcement.
- **Python `sqlite3` module** — embedded SQL and database connectivity (standard library).
- **Git and GitHub** — version control, source code, and project documentation.

## Repository Structure

```text
reliable-rentals/
├── README.md
├── .gitignore
├── src/
│   └── reliable_rentals.py
├── docs/
│   └── [Reports for Parts 1, 2, and 3]
└── screenshots/
    └── [Database contents and transaction results]
```

- `src/` contains the Python implementation, including schema creation, sample data, table display queries, and the five SQL transactions.
- `docs/` contains the conceptual design, logical design, and implementation reports.
- `screenshots/` contains evidence of database contents and transaction outputs.
- `.gitignore` excludes the locally generated `reliable_rentals.db` database file.

## Getting Started

### Requirements

Install Python 3 with its standard `sqlite3` module. No third-party Python packages are required by the documented implementation.

### Running the Project

Clone the repository and run the Python script from the repository root:

```bash
git clone https://github.com/lermilio/reliable-rentals.git
cd reliable-rentals
python src/reliable_rentals.py
```

If your system uses `python3` instead of `python`, run `python3 src/reliable_rentals.py`.

The program creates or opens `reliable_rentals.db`, enables foreign key enforcement, creates the five tables, loads sample data, displays the initial table contents, and executes the five example transactions. Results are printed to the terminal.

For a clean demonstration, run with a fresh database. Existing database contents may affect the output of subsequent runs because the example transactions insert and update records. Back up any data you wish to retain before removing a locally generated database.

## Testing and Demonstration

The implementation report documents five initial records per relation and the execution of all five transactions. The sample data includes an outlet without vehicles, an open hire agreement, optional fax values, and clients with matching license numbers issued by different states. These examples demonstrate the schema's business rules and provide meaningful inputs for the rental operations.
