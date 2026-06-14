# Football Ticket Booking System

**Name:** Md. Affan Hossain Rakib  
**Email:** affanhossainrakib@gmail.com

---

## Submission Links

| Item | Link |
|------|------|
| ERD (Draw.io) | [View ERD](https://drive.google.com/file/d/1FXpI90cx8fh-_J4ozw28TC2wKkLAkT8O/view?usp=drive_link) |

---

## Project Structure

```
Football-Ticket-Booking-System/
├── QUERY.sql    # DDL (CREATE TABLE) + all 7 SQL queries
└── README.md    # This file
```

---

## Database Schema

Three tables model the system:

**Users** — registered fans and staff  
**Matches** — tournament fixtures with pricing and availability  
**Bookings** — transactional records linking a user to a match

### Relationships

```
users  ──< bookings >──  matches
  1          N    N          1
```

- One **user** can place many **bookings** (1:N)
- One **match** can have many **bookings** (1:N)
- Each **booking** row maps exactly one user to one match

---

## SQL Queries

| # | Description | Concepts |
|---|-------------|----------|
| 1 | Champions League matches with Available status | `WHERE` |
| 2 | Users whose name starts with 'Tanvir' or contains 'Haque' | `ILIKE` |
| 3 | Bookings with missing payment status | `IS NULL`, `COALESCE` |
| 4 | Booking details with user name and fixture | `INNER JOIN` |
| 5 | All users and their bookings (including no-booking fans) | `LEFT JOIN` |
| 6 | Bookings above the average total cost | Subquery, `AVG` |
| 7 | Top 2 expensive matches skipping the highest | `ORDER BY`, `LIMIT`, `OFFSET` |

---

## How to Run

Requires **PostgreSQL**. Run the file against any database:

```bash
psql -U postgres -d your_database -f QUERY.sql
```

The script drops and recreates all tables before inserting seed data, so it is safe to run multiple times.
