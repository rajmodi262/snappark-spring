# SnapPark

32 drivers tap "book" on the same parking bay at the same moment. Exactly one gets it.

![32 requests, one winner: before and after the fix](docs/images/race.svg)

This is the booking service behind a parking app. A driver scans a QR code, holds a bay for five minutes, checks in and pays by the half hour.

## The bug that started it

My [first version](https://github.com/rajmodi262/SnapPark-Smart-Parking) kept the holds in memory. When a hold ran out, several waiting drivers could be told "you won". I put the same check-then-write logic into this service as a test: 10 of 32 drivers won the same bay. Why 10? That is the size of the database connection pool. With 20 connections, up to 20 won.

Now the database decides. One conditional update sets the bay to "held", and only one request can match it. All others get a clear "no".

## How it is checked

- 66 tests run against a real PostgreSQL database. They cover about 95% of the lines.
- The race test sends 32 requests at once, five times per case.
- A security scan stops the build if it finds a medium or high problem.

## Run it

You need Docker.

```bash
git clone https://github.com/rajmodi262/snappark-spring.git
cd snappark-spring
docker compose up --build
```

The service runs on port 8080. Run the tests with `./mvnw verify`.

## Built with

Java 21, Spring Boot, PostgreSQL, Flyway, Testcontainers, Docker, Jenkins, GitHub Actions.

## Data model

```mermaid
erDiagram
  parking_slot ||--o{ parking_session : has
  parking_slot {
    bigint id
    varchar slot_number
    integer floor_no
    varchar type
    varchar status
    varchar held_by
    timestamp hold_expires_at
    bigint version
  }
  parking_session {
    bigint id
    bigint slot_id
    varchar driver_id
    varchar vehicle_number
    varchar vehicle_type
    timestamp entry_time
    timestamp exit_time
    numeric rate_per_hour
    numeric amount
  }
```

## Limits

- The phone sends its own driver number, and anyone who knows the number of a stay can read or end it. A real product would need a signed token.
- The vehicle type comes from the bay. A car on a bike bay pays the bike price.
- This is the service only. It has no screens.
- It was never used in a real car park.

Design, security and API: [full description](docs/FULL_README.md). Licence: [MIT](LICENSE)
