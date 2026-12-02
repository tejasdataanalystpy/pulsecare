# PulseCare — Online Appointment & Medical Records System

A healthcare management web application built with **Java 17, Spring Boot 3, Spring Security, Spring Data JPA (Hibernate), Thymeleaf and MySQL**.
It brings patients, doctors, laboratory staff, pharmacy staff, front-desk staff and administrators onto one secure, connected medical record.

> **Academic project.** All doctors, patients, hospitals and medical entries are **fictional demo data**. This is not a medical device and must not be used with real patient information.

---

## 1. Build status (phased delivery)

The project was built in phases and stayed runnable after each one. **All modules are now implemented.**

| Phase | Scope | Status |
|---|---|---|
| 1 | Maven project, 20 entities, repositories, Spring Security + BCrypt, login/registration/OTP reset, design system, landing page, doctor search, role dashboards, notifications | ✅ Done |
| 2 | Appointment booking (slot picker), reschedule, cancel, confirm, complete; patient profile & emergency card; doctor profile & weekly availability; front-desk appointment desk | ✅ Done |
| 3 | Medical records timeline, secure file uploads/downloads, prescriptions (create, print), doctor patient charts, care-team access rules | ✅ Done |
| 4 | Laboratory (order → process → result + attachment) and pharmacy (dispense queue, partial dispensing, inventory & low stock) | ✅ Done |
| 5 | Payments (demo gateway, invoices, receipts, desk collection, refunds) and administration (users, doctors, patients, appointments, hospitals, audit logs, reports with CSV export, analytics) | ✅ Done |
| 6 | PulseCare branding (logo, favicon), dialog layering fix, **PulseCare Assistant** chat widget | ✅ Done |

---

## 2. Features

**Public site**
- Landing page, **Find Doctors** with server-side search, filters, sorting and pagination, doctor profiles (by random public id), About and Contact

**Authentication & security**
- Patient registration with full server-side Bean Validation, login with remember-me, role-based redirect, generic error messages (no account enumeration)
- Forgot password with **6-digit OTP** (hashed, expiring, attempt-limited); demo mode shows the code on screen
- BCrypt (strength 12) for passwords and OTP codes
- URL rules + `@PreAuthorize` on every role controller + ownership checks in services (404 for other people's data)
- Non-guessable UUID `publicId` in every URL, CSRF on all forms, session-fixation protection, `X-Frame-Options: DENY`
- Audit log for sign-ins, failed sign-ins, account changes, clinical actions, payments, file downloads and exports

**Appointments** — slot-based booking, reschedule, cancel (with automatic refund/void of the invoice), confirm, complete with visit summary, history timeline, printable slip

**Medical records, prescriptions, lab and pharmacy** — timeline per patient, uploads validated by type, size and file signature, prescriptions with printable layout, lab orders with results and attachments, pharmacy dispensing with stock checks and low-stock alerts

**Payments (Phase 5)**
- Every booking raises an invoice. Patients pay online by **UPI, card or net banking** through the `PaymentGateway` interface
- Ships with `DemoPaymentGateway` (`app.payment.gateway=demo`) — no real money. Test data: UPI `fail@demo` and card `4000 0000 0000 0002` are declined; any other valid UPI ID / card (e.g. `4242 4242 4242 4242`) succeeds
- Card number and CVV are never stored or logged — only a masked reference such as `Card •••• 4242` and the gateway transaction id
- Declined attempts keep the invoice payable and show the reason; printable/PDF receipts with PAID / REFUNDED / DUE stamp
- Front desk and admins can mark an invoice as **collected at the desk** (cash or insurance); admins can **refund** with a reason

**PulseCare Assistant chat bot (Phase 6)**
- Floating “Ask PulseCare” button on the public site and in every signed-in workspace; full-screen on phones
- Suggests the right specialist for everyday symptoms (e.g. *skin rash → Dermatologist*) and links to matching doctors — always with a “not a diagnosis” note
- Flags emergencies first (chest pain, breathing trouble, stroke signs …) with **112 / 108** advice; crisis messages show the Tele-MANAS helpline **14416**
- Signed-in patients can ask about **their own** next appointment, pending bills, latest prescription and lab results; doctors can ask about today's schedule
- How-to answers for booking, rescheduling, cancelling, payments, refunds, passwords, records, fees and hospital locations
- Rule-based and offline: no external AI service or API key. Messages are not stored or logged; endpoint `POST /chatbot/message` keeps CSRF protection and is rate-limited (20 messages/minute per session). An AI-backed version can be added behind the `ChatbotService` interface

**Administration (Phase 5)**
- **Users:** search by role / state, create front-desk, laboratory, pharmacy and admin accounts, enable / disable sign-in (cannot disable yourself or the last admin)
- **Doctors:** onboard (account + profile + default Mon–Fri schedule), edit profile, fee, hospital and booking status
- **Patients:** directory and overview (contact, activity counts, appointments, invoices — no clinical notes; viewing is audited)
- **Appointments:** system-wide search by status, date range, patient ID, doctor or reference; confirm / cancel
- **Payments:** all invoices with totals, filters, collect, refund and receipts
- **Settings:** hospitals and clinics (add, edit, activate / deactivate) and a read-only view of the system configuration (secrets are never shown)
- **Audit logs:** search by user, action, role and date; quick filters; CSV export
- **Reports:** any date range — appointment outcomes, per-doctor performance, revenue by method, refunds, outstanding invoices, lab and pharmacy activity; print and **CSV export** (protected against spreadsheet formula injection)
- **Analytics:** daily appointments (30 days), busiest weekdays, monthly revenue and registrations (6 months), demand by specialization

**Dashboards (real database data)**
- **Patient:** greeting, profile-completion meter, next appointment with live countdown, quick actions, stats, upcoming appointments, medical timeline preview, health overview (blood group, BMI, allergies), prescriptions, lab reports, notifications
- **Doctor:** today’s schedule, weekly appointment chart, status breakdown, upcoming visits, recent records, quick actions
- **Admin:** users / doctors / patients / appointments / revenue, 7-day volume chart, status chart, recent appointments, payments, registrations, audit trail
- **Laboratory:** order queue, processing, completed today, recent results
- **Pharmacy:** dispense queue, partially dispensed, low-stock medicines
- **Front desk:** today’s appointments across doctors, new registrations
- **Notification centre** for every role: bell with unread count, dropdown, full page, filter, mark read / mark all read

---

## 3. Technology stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.3 (Web MVC, Data JPA, Security, Validation, Mail) |
| ORM | Hibernate 6 |
| Database | MySQL 8 (H2 is used **only** by automated tests) |
| Views | Thymeleaf + `thymeleaf-extras-springsecurity6` |
| Front end | HTML5, CSS3 (custom design system, no Bootstrap), vanilla JavaScript |
| Icons / font | Font Awesome 6 (CDN), Inter (Google Fonts) — falls back to system fonts if offline |
| Build | Maven |

---

## 4. Architecture

```
Browser ──► Spring Security filter chain (URL rules, CSRF, session)
        ──► Controller (@PreAuthorize, validation, view selection — thin)
        ──► Service interface ──► ServiceImpl (business rules, ownership checks, audit, notifications)
        ──► Spring Data JPA Repository ──► MySQL
        ◄── Thymeleaf templates (layouts + fragments) ◄── DTOs / entities
```

```
src/main/java/com/example/healthcare/
├── HealthcareApplication.java
├── config/        SecurityConfig, DataInitializer (demo seed), GlobalModelAdvice, ViewHelper
├── controller/    Home, PublicDoctor, Auth, Dashboard, Patient, Doctor, Admin, Lab, Pharmacy, Staff,
│                  Notification, AccessDenied, UpcomingModule (temporary)
├── dto/           RegisterRequest, ContactRequest, ForgotPasswordRequest, ResetPasswordRequest,
│                  DoctorDTO, DoctorSearchCriteria, ChartBar
├── entity/        20 JPA entities + 1 embeddable + enums/
├── exception/     ResourceNotFoundException, BusinessException, GlobalExceptionHandler
├── repository/    20 Spring Data repositories
├── security/      AppUserDetails, AppUserDetailsService, login success/failure & logout handlers
├── service/       interfaces (User, AuditLog, Notification, Otp, MessageSender, Doctor, Patient, Dashboard)
│   └── impl/      implementations (incl. DemoMessageSender / SmtpMessageSender)
└── util/          ReferenceGenerator, MaskingUtil, AvatarPalette, AppDateUtils

src/main/resources/
├── application.properties
├── static/css/    base.css (tokens + components), site.css (public + auth), app.css (dashboards)
├── static/js/     app.js (menus, toasts, modals, validation, OTP, counters, countdown)
└── templates/
    ├── layouts/   public.html, app.html, auth.html
    ├── fragments/ head, public (navbar/footer), app (sidebar/topbar), ui (toasts, modal, empty state), error
    ├── auth/  doctors/  patient/  doctor/  admin/  lab/  pharmacy/  staff/  notifications/  error/
    ├── index.html, about.html, contact.html, module-pending.html, error.html
```

> Spring Boot looks for custom error pages in `templates/error/` (singular), so that folder name is used instead of `errors/`.

---

## 5. Database design

Tables are generated by Hibernate from the entities (`spring.jpa.hibernate.ddl-auto=update`). Every table has `id` (PK), `public_id` (unique UUID used in URLs), `created_at`, `updated_at`.

| Entity / table | Purpose | Key relationships |
|---|---|---|
| `User` / `users` | Login account, role, BCrypt hash | 1–1 Patient / Doctor / Admin / Staff |
| `Patient` / `patients` | DOB, gender, blood group, allergies, conditions, medications, emergency contact (embedded) | → users |
| `Doctor` / `doctors` | Speciality, qualification, experience, fee, languages | → users, → hospitals |
| `Admin` / `admins`, `Staff` / `staff` | Admin and staff profiles (front desk, lab, pharmacy) | → users, → hospitals |
| `Hospital` / `hospitals` | Hospitals & clinics | |
| `DoctorAvailability` | Weekly consultation windows + slot length | → doctors |
| `Appointment` | Date, time, status, reason, notes, reference | → patients, → doctors |
| `AppointmentHistory` | Every status change | → appointments, → users |
| `MedicalRecord` | Timeline entry (consultation, diagnosis, lab, vaccination, document…) | → patients, doctors, appointments, hospitals |
| `VaccinationRecord` | Immunisations | → patients |
| `Prescription` / `PrescriptionItem` | Prescription header and medicine lines, dispense status | → patients, doctors, appointments; items → medicines |
| `Medicine` | Pharmacy catalogue & stock | |
| `LabReport` | Test order + result, reference range, status | → patients, doctors, appointments |
| `FileAttachment` | Metadata of uploaded files (bytes stored outside `static/`) | → patients, records, lab reports, prescriptions |
| `Payment` | Invoice, amount, status, transaction id, gateway | → patients, appointments |
| `Notification` | In-app notifications | → users |
| `AuditLog` | Security-relevant actions | (stores e-mail/role text, no FK) |
| `OtpToken` | Hashed one-time codes | → users |

Indexes exist on foreign keys used for lookups (patient+date, doctor+date, statuses, recipient+read, audit time).

---

## 6. Setup

### 6.1 Prerequisites
- **JDK 17** or newer
- **Eclipse IDE for Enterprise Java and Web Developers** (2023-09 or newer recommended; Maven support “m2e” is built in). Optional: *Spring Tools 4* plugin from the Eclipse Marketplace
- **MySQL 8.x** running locally

### 6.2 Create the database
```sql
CREATE DATABASE careplus_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
-- optional dedicated user
CREATE USER 'careplus'@'localhost' IDENTIFIED BY 'choose-a-password';
GRANT ALL PRIVILEGES ON careplus_db.* TO 'careplus'@'localhost';
FLUSH PRIVILEGES;
```
(The JDBC URL also has `createDatabaseIfNotExist=true`, so step one is optional for a root user.)

### 6.3 Configure credentials (no secrets in code)
`application.properties` reads everything sensitive from environment variables:

| Variable | Default (local dev) | Meaning |
|---|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/careplus_db?...` | JDBC URL |
| `DB_USERNAME` | `root` | MySQL user |
| `DB_PASSWORD` | *(empty)* | MySQL password |
| `DEMO_PASSWORD` | `Demo@1234` | Password given to every seeded demo account (stored hashed) |
| `SEED_DEMO_DATA` | `true` | Seed demo data when the database is empty |
| `OTP_DEMO_MODE` | `true` | Show OTP on screen instead of e-mailing it |
| `MAIL_ENABLED`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | disabled | Real SMTP e-mail |
| `REMEMBER_ME_KEY` | dev value | Secret for remember-me cookies — **change in production** |
| `PAYMENT_GATEWAY`, `PAYMENT_API_KEY`, `PAYMENT_API_SECRET` | `demo` | Reserved for the payment phase |
| `UPLOAD_DIR` | `./uploads` | Where uploaded files will be stored |

**In Eclipse:** *Run → Run Configurations… → Spring Boot App (or Java Application) → HealthcareApplication → Environment* → add `DB_PASSWORD` (and others as needed).

### 6.4 Import into Eclipse
1. *File → Import… → Maven → Existing Maven Projects* → select the `online-healthcare-system` folder → *Finish*.
2. Wait for Maven to download dependencies (first time needs internet).
3. Right-click the project → *Maven → Update Project…* → *OK*.
4. Make sure the project uses JDK 17+: right-click → *Properties → Java Build Path → Libraries*.

### 6.5 Run
- Right-click `HealthcareApplication.java` → *Run As → Spring Boot App* (or *Java Application*).
- Or from a terminal: `mvn spring-boot:run`
- Open **http://localhost:8080**

On the first start the console shows `Empty database detected - seeding DEMO data`.

### 6.6 Run the automated tests
Right-click `src/test/java` → *Run As → JUnit Test* (or `mvn test`). Tests use an in-memory H2 database, so MySQL is not required. They check that every page renders, login/registration/OTP reset work, role boundaries hold, and the main workflows (booking, records, lab, pharmacy, payments, refunds, admin management and CSV exports) behave correctly.

---

## 7. Demo accounts

All demo accounts share the password from `DEMO_PASSWORD` (default **`Demo@1234`**). The login page has one-click buttons that fill in the e-mail.

| Role | E-mail | Demo person |
|---|---|---|
| Patient | `patient@careplus.demo` | Aarav Patel (has appointments, records, prescriptions, lab reports, payments) |
| Patient | `meera.joshi@careplus.demo` | Meera Joshi |
| Patient | `rohan.verma@careplus.demo` | Rohan Verma |
| Doctor | `ananya.sharma@careplus.demo` | Dr. Ananya Sharma — Cardiologist (busy schedule today) |
| Doctor | `rahul.mehta@careplus.demo` | Dr. Rahul Mehta — Dermatologist |
| Doctor | `priya.deshmukh@careplus.demo` | Dr. Priya Deshmukh — General Physician |
| Doctor | `vikram.iyer@`, `sara.khan@`, `arjun.nair@careplus.demo` | Orthopaedics, Paediatrics, Neurology |
| Admin | `admin@careplus.demo` | Neha Kulkarni |
| Front desk | `staff@careplus.demo` | Sneha Pillai |
| Laboratory | `lab@careplus.demo` | Kavya Rao |
| Pharmacy | `pharmacy@careplus.demo` | Imran Shaikh |

Seeded dates are relative to the day you first start the app, so dashboards always show “today”, “upcoming” and “past” items. To re-seed, drop and re-create the database.

---

## 8. Security notes
- Passwords and OTP codes are stored only as BCrypt hashes; the demo password is configuration, not code.
- Authorisation is enforced on the server three ways: URL rules, `@PreAuthorize`, and ownership checks in services (patients can only load their own data; notification actions look up by recipient + public id and return 404 otherwise).
- Medical data is never put in logs or audit descriptions; e-mails are masked in logs and admin lists.
- File uploads are validated by extension, size (10 MB) and file signature, stored with random names outside the web root, and downloaded only after an authorisation check.
- Payment card numbers and CVVs never reach the database or the logs; the payment gateway API key/secret are read from `PAYMENT_API_KEY` / `PAYMENT_API_SECRET` environment variables.
- CSV exports contain administrative fields only and neutralise cells starting with `=`, `+`, `-` or `@`.
- The OTP demo mode and seed data must be switched off (`OTP_DEMO_MODE=false`, `SEED_DEMO_DATA=false`) for any non-demo deployment.

---

## 9. Screenshots
_Add screenshots here after running the project:_
- `docs/screenshots/landing.png` — Landing page
- `docs/screenshots/doctors.png` — Find Doctors
- `docs/screenshots/patient-dashboard.png` — Patient dashboard
- `docs/screenshots/doctor-dashboard.png` — Doctor dashboard
- `docs/screenshots/admin-dashboard.png` — Admin dashboard
- `docs/screenshots/checkout.png` — Patient checkout
- `docs/screenshots/admin-reports.png` — Admin reports

---

## 10. Future enhancements
Video consultations · SMS/WhatsApp reminders · real payment gateway (Razorpay/Stripe): add a `PaymentGateway` implementation with `@ConditionalOnProperty(name = "app.payment.gateway", havingValue = "razorpay")` · e-mail 2FA on login (OTP service already in place) · FHIR/HL7 export · PDF generation for prescriptions and reports · multi-language UI · dark mode.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| `Communications link failure` | MySQL is not running, or the port/URL is wrong. Check `DB_URL`. |
| `Access denied for user 'root'@'localhost'` | Set `DB_PASSWORD` in the Eclipse run configuration. |
| `Public Key Retrieval is not allowed` | Keep `allowPublicKeyRetrieval=true` in the URL (already set) or use a non-root user. |
| Red `pom.xml` / missing classes in Eclipse | *Maven → Update Project* with *Force Update of Snapshots/Releases* ticked; check internet/proxy. |
| `Unsupported class file major version` | Eclipse is running the project with an older JDK — select JDK 17+. |
| Port 8080 already in use | Set `PORT=8081` (environment) or stop the other app. |
| Can’t log in with demo accounts | The database already had users before seeding; drop/re-create `careplus_db` and restart. |
| Icons/fonts missing | You are offline; the UI falls back to system fonts and still works. |
| `No qualifying bean of type 'PaymentGateway'` | `app.payment.gateway` is set to a provider that has no implementation yet. Use `demo`. |
| Old “being built” page still appears | Delete `UpcomingModuleController.java` and `templates/module-pending.html` if your copy still maps URLs, then *Project → Clean*. |

## Validation and appointment approval safeguards

The server now validates patient, doctor, staff and contact names consistently (letters with normal spaces, apostrophes, dots and hyphens; no email addresses or numeric names). Email inputs require a syntactically valid address with a dotted domain and a 2-63 letter top-level domain; common endings such as `.com` and `.in` are accepted; Gmail addresses must use `@gmail.com` (not `@gmail.in`). Patient date-of-birth validation rejects future/today dates and ages over 100 while allowing an age of exactly 100.

Pending and rescheduled appointment requests use a persisted approval clock. The application sends the assigned doctor a reminder after 30 minutes and another after 2 hours. After 4 hours, it sends an escalation notification to administrators and front-desk staff with a direct link to the appointment. The scheduler checks once per minute by default (`APPOINTMENT_ESCALATION_SCAN_MS` can override this interval). Reminder/escalation flags are stored on the appointment so notifications are not repeated after application restarts. Rescheduling starts a new approval-reminder cycle. The scheduler never confirms, cancels or reassigns an appointment automatically; an authorised doctor/admin/front-desk user must take the appropriate action.
