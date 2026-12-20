# EventHive

EventHive is a small event-booking database. Organizers publish events with a
fixed number of seats and a ticket price, and users book tickets for those
events. A single booking can cover several tickets, and a cancelled booking
releases its seats again while staying in the booking history.

This repository contains the four PostgreSQL reports an organizer asked for:
which events have never been booked, which tech events still have seats, the
full booking history, and the ticket sales and revenue per event.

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

```sql
CREATE DATABASE eventhive;
```

Then, connected to `eventhive`, run `schema.sql`, then `seed.sql`, then the
statements in `queries.sql`.
