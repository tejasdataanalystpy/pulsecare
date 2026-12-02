# PulseCare implementation changes

## Functional changes
- Added a reusable `@ValidPatientAge` validator and applied it to patient registration and profile updates. It rejects today/future dates and ages above 100; age 100 is allowed.
- Strengthened email validation on registration, password reset, public contact, doctor onboarding and staff-account forms. The address must have a dotted domain and a 2-63 character alphabetic TLD, including `.com` and `.in`; Gmail addresses must use `@gmail.com`.
- Standardised name validation for patient, emergency-contact, doctor, staff and public-contact names. Names cannot contain digits or email-address characters.
- Added persisted appointment approval timestamps and reminder/escalation flags.
- Added a scheduled approval workflow: doctor reminder at 30 minutes, second reminder at 2 hours, and admin/front-desk escalation at 4 hours.
- Added separate admin and staff deep links for follow-up. Rescheduling resets the reminder cycle.
- The scheduler does not automatically confirm, cancel or reassign appointments.
- Added validation regression tests for email domains, name fields and the 100-year boundary.

## Presentation preservation
- No HTML, CSS, dashboard layout, or existing navigation files were changed.

## Build verification
- Maven tests could not be executed in this editing environment because Maven is not installed and package installation timed out. The project includes the added regression tests for execution with `mvn test` in the user's development environment.

## Final merge additions
- Removed Gmail `.com`-only restriction; stricter email pattern (no `..`, proper TLD) on all forms.
- Admin/staff follow-up recording (stored in appointment status history, status unchanged).
- 4-hour escalation message shows booking time and wait duration.
- Alternative doctor with patient consent: admin/staff propose, patient accepts/declines, reminder cycle resets on accept.
- New column: `appointments.proposed_doctor_id` (auto-added by Hibernate `ddl-auto=update`).

## Master-prompt enhancements (Nov 2026)
- **AccessMap** (`/accessibility`, `/admin/accessibility`): Leaflet/OpenStreetMap map, hospital search, facility status
  (Available / Not available / Unknown - default Unknown), floor-wise text guide, verification flag + date, directions link.
  No coordinates or facilities are invented: hospitals appear on the map only after an admin enters coordinates.
- **Smart intake** (`/patient/intake`): welcome + language preference, 4-step flow (details, condition, care needs, review),
  saved after each step, one draft per patient, duplicate-submit protection, DB-configurable questions
  (`/admin/intake-questions`, seeded once by `IntakeQuestionSeeder`), emergency "seek immediate help" warning, no diagnosis/scoring.
- **Staff routing** (`/care/intake`): staff/admin review, choose pathway (Emergency, General, Specialist, Nurse assessment,
  Existing appointment), write patient next steps; full history; doctors read questionnaires of their own patients.
- **Progress tracker**: 5 stages, exact no-wait-time statement, preparation instructions, hospital info, FAQs, notifications on every change.
- **Approval follow-up**: `/admin/approvals` + admin/doctor dashboard cards showing pending duration (read-only; nothing auto-confirmed).
- **Validation**: central `ValidationPatterns` (names: letters/spaces/hyphens/apostrophes; strict email). Doctor form accepts an optional "Dr." title.
- Schema changes are additive only; see `database/migration-2026-11-enhancements.sql`.
- Tests: `EnhancementModulesTests` (7 tests). Full suite 54/54 passing (run with JUnit outside Maven; Maven Central unavailable in the build sandbox).
