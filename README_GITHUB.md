# PulseCare - Online Appointment & Medical Records System

A single-hospital healthcare management system built as a final-year BCA capstone project.

**All data in this project is fictional.** PulseCare Multispeciality Hospital does not exist, the
patients and doctors are invented, and the payment and ambulance workflows are demonstrations - no
real money moves and no real ambulance is dispatched.

## What it does

Six roles, each with its own dashboard and permissions: **patient, doctor, administrator, front
desk, laboratory and pharmacy**.

| Area | Features |
|---|---|
| Appointments | Booking against live doctor availability, doctor approval or rejection with a reason, reminders after 30 minutes and 2 hours, escalation to an administrator after 4 hours |
| Medical records | Consultation notes, prescriptions, laboratory reports and documents on one timeline |
| Payments | Consultation fees, invoices and receipts, plus a full refund workflow where a request is only completed once the gateway confirms it |
| Emergency card | A printable card with a QR code; scanning it opens the patient's allergies, conditions, medicines and emergency contact without a login |
| Hospital Explorer | An interactive SVG floor plan, a 360-degree model of the building, keyword and voice department search, and an OpenStreetMap location |
| Ambulance | A public request form, front-desk dispatch with a vehicle fleet, and status tracking by code |
| Accessibility | Entrances, lifts, ramps and washrooms recorded per facility, with verification dates |

## Built with

Java 17 · Spring Boot 3.3.5 · Spring Security · Spring Data JPA / Hibernate · Thymeleaf · MySQL ·
Maven. The only third-party browser libraries are Leaflet (maps) and Three.js (the 360-degree view).

## Running it

1. Install Java 17 and MySQL. The database `careplus_db` is created on first run.
2. Copy the example configuration and fill in your own database details:

   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```

3. Set your database password in that file (or as the `DB_PASSWORD` environment variable).
4. Run it:

   ```bash
   mvn spring-boot:run
   ```

5. Open <http://localhost:8080>.

Demo accounts are seeded on first start. They all share the password `Demo@1234`:
`patient@careplus.demo`, `priya.deshmukh@careplus.demo`, `admin@careplus.demo`,
`staff@careplus.demo`, `lab@careplus.demo`, `pharmacy@careplus.demo`.

Set `SEED_DEMO_DATA=false` before deploying anywhere reachable, or those accounts will exist there too.

## Tests

```bash
mvn test
```

130 automated tests cover appointment booking and rejection, refunds, role-based access, the QR
encoder, registration validation, the emergency card and the ambulance workflow.

## Documentation

* `TEST_CHECKLIST.md` - 30 manual tests
* `VIVA_DEMO_GUIDE.md` - how to run through the project in ten minutes
* `database/SCHEMA_SECURITY_REVIEW.md` - database and security review, including known limitations
* `SINGLE_HOSPITAL_AUDIT.md` - confirmation that the system is built for one hospital
* `database/` - optional SQL migration scripts

## Status and limitations

This is a student project, not a medical product. Known limitations are listed honestly in
`database/SCHEMA_SECURITY_REVIEW.md`: the payment gateway is a demo implementation, refunds are not
connected to a live provider, and the emergency QR link only works across devices once the
application is reachable at a real address (`app.public-base-url`).
