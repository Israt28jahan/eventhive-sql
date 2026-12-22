# EventHive

EventHive is a small event-booking database. Organizers publish events with a
fixed number of seats and a ticket price, and users book tickets for those
events. A single booking can cover several tickets, and a cancelled booking
releases its seats again while staying in the booking history.

This repository contains the four PostgreSQL reports an organizer asked for:
which events have never been booked, which tech events still have seats, the
full booking history, and the ticket sales and revenue per event.

**Live case study:** https://israt28jahan.github.io/portfolio/projects/eventhive.html

![Entity relationship diagram: users, events and bookings](screenshot.png)

## 🎯 The problem this solves

An organizer running an event-ticketing platform has four questions that a spreadsheet
cannot answer reliably once there is real data:

1. Which events have I published that **nobody has booked at all**?
2. Which **tech events still have seats** left to sell?
3. What is the **full booking history** — who booked what, when, and for how much?
4. How many **tickets sold and how much revenue** has each event made?

The hard part is not writing four queries. It is designing a schema where those answers
cannot be wrong: where a cancelled booking disappears from revenue but stays in the
history, where seats cannot go negative, where a price change today does not quietly
rewrite last week's receipts, and where an event with zero bookings still shows up in a
report rather than vanishing because of an inner join.

## ✨ Features

- **Three tables** — `users`, `events`, `bookings` — with primary keys, foreign keys and timestamps
- **Two roles** on one table: `attendee` (default) and `organizer`, both able to book
- **Many-to-many attendance** resolved through `bookings`, kept separate from the organizer relationship
- **Constraints that enforce the rules in the database**: positive capacity, `available_seats` between 0 and `total_seats`, non-negative price, at least one ticket per booking, unique email
- **`BEFORE UPDATE` triggers** that keep `updated_at` current on all three tables
- **Money as `NUMERIC(10,2)`**, with each booking storing the total that applied when it was made
- **Soft cancellation**: cancelled bookings stay in the history and drop out of sales and revenue
- **Four reporting queries** checked line by line against the expected output
- **Seed data** so every report can be run and verified immediately

## 🧰 Built with

| Technology | Usage |
| --- | --- |
| **PostgreSQL 14+** | The database itself: tables, constraints, triggers, reporting queries |
| **SQL** | Everything — schema, seed data and reports are plain `.sql` files, no ORM or framework |
| **PL/pgSQL** | The small trigger function that refreshes `updated_at` |
| **Beekeeper Studio** | The client used to run and check the queries |
| **draw.io** | The entity relationship diagram above |

## 📦 Dependencies

**No packages to install.** The only requirement is a running **PostgreSQL 14 or newer**
server and any client that can execute a `.sql` file — `psql`, Beekeeper Studio, pgAdmin
or DBeaver all work.

## Tables

| Table | What it holds |
|---|---|
| `users` | Accounts. Each has a unique email and a role: `attendee` (default) or `organizer`. Both roles can book tickets. |
| `events` | Events. Each has a title, category, start date and time, location, seat counts, ticket price and an organizer. |
| `bookings` | One booking of one or more tickets, by one user, for one event. Status is `confirmed` (default) or `cancelled`. |

All three tables have an `id` primary key and `created_at` / `updated_at`
timestamps. `updated_at` is refreshed by a `BEFORE UPDATE` trigger.

## Relationships

| Relationship | Forward | Reverse | How to read it |
|---|---|---|---|
| A user organizes events | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| A user makes bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user. |
| An event receives bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for exactly one event. |

Attendance between users and events is many-to-many: a user can attend many
events and an event can have many attendees. That relationship is not a
connector of its own; it is resolved through the `bookings` table, which sits
between `users` and `events` and carries `attendee_id` and `event_id`. The
organizer relationship is separate from attendance: `events.organizer_id` points
at the user who runs the event, not at someone attending it.

## Rules the data follows

- Capacity is positive, and `available_seats` stays between 0 and `total_seats`.
- Price can be zero but never negative, and money is stored as `NUMERIC(10,2)`.
- A booking reserves at least one ticket.
- A booking stores the total that applied at the time it was made, so a later
  price change does not rewrite earlier totals.
- Cancelled bookings stay in the history but are excluded from ticket sales and
  revenue. An event whose bookings were all cancelled still has booking history.

## Files

| File | Purpose |
|---|---|
| `queries.sql` | The four reports, labelled `-- Query 1` to `-- Query 4`. |
| `schema.sql` | Table definitions, constraints and the `updated_at` triggers. |
| `seed.sql` | The sample rows used to check the reports. |

## Running it

**1. Clone the repository**

```bash
git clone https://github.com/Israt28jahan/eventhive-sql.git
cd eventhive-sql
```

**2. Create the database**

```sql
CREATE DATABASE eventhive;
```

**3. Connected to `eventhive`, run the files in this order**

```bash
psql -d eventhive -f schema.sql
psql -d eventhive -f seed.sql
psql -d eventhive -f queries.sql
```

In a GUI client such as Beekeeper Studio, switch the database dropdown to `eventhive`,
then open and run `schema.sql`, `seed.sql` and `queries.sql` in that order.

## 🤔 Why these technologies

| Choice | Reason |
| --- | --- |
| **PostgreSQL, not MySQL or MongoDB** | The whole point of this project is rules the data cannot break. Postgres has real `CHECK` constraints, proper `NUMERIC` arithmetic for money and trigger functions — MySQL ignored `CHECK` for years, and a document store would push every one of these rules back into application code. |
| **Plain `.sql` files, no ORM** | A migration tool would hide exactly the thing being marked. Keeping schema, seed and reports as three readable files means anyone can open them and see what the database is doing. |
| **`NUMERIC(10,2)` for money, not `FLOAT`** | Floating point cannot represent `0.10` exactly, and errors compound across a revenue sum. `NUMERIC` is slower and correct, which is the right trade for money. |
| **A `status` column instead of deleting rows** | The organizer asked for full booking history. A deleted row has no history; a `cancelled` row has both. |
| **Triggers for `updated_at`** | If the application has to remember to set it, one day it will not. The database never forgets. |

## 🧗 Challenges I faced

**`WHERE` runs before groups exist.** I kept putting `COUNT(*)` inside `WHERE` and getting
an error. The order of execution explained it: rows are filtered first, grouped second, so
counting cannot happen before the groups are made. Conditions on a group belong in
`HAVING`, not `WHERE`.

**An inner join hides exactly what the report is looking for.** The first query asks which
events have *never* been booked. Joining `events` to `bookings` normally throws those rows
away — the events with no matching booking are the ones that disappear. A `LEFT JOIN` with
`WHERE b.id IS NULL` keeps them, which felt backwards until I drew it out.

**Cancelled bookings belong in two places at once.** They must appear in the booking
history and must not appear in sales or revenue. Deleting them loses the history; counting
them inflates the revenue. Filtering on `status = 'confirmed'` inside the aggregate — and
not in the history query — was the answer.

**A price change should not rewrite the past.** My first design calculated each booking's
total by multiplying tickets by the event's current price. Raising the ticket price would
then silently change what everyone had already paid. Storing the total on the booking row
at the moment it is made fixes it, and is why `bookings` has its own money column.

**Many-to-many has no table of its own here.** Users attend many events and events have
many attendees, so I expected to need a join table. `bookings` already is one: it sits
between `users` and `events` and carries both ids, plus the ticket count and total. Adding
a separate table would have duplicated it.

## 🔗 Links

| | |
| --- | --- |
| 🌐 Live case study | https://israt28jahan.github.io/portfolio/projects/eventhive.html |
| 💻 Related API using the same model | https://github.com/Israt28jahan/my-ticket-booking |
| 👤 Author | [Israt Jahan](https://github.com/Israt28jahan) · [LinkedIn](https://www.linkedin.com/in/israt-jahan-ml) |
