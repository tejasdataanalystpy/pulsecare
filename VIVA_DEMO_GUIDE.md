# PulseCare - delivery notes and viva demo guide (Phase 11)

Project: PulseCare, an online appointment and medical records system.
Stack: Java 17, Spring Boot 3.3.5, Thymeleaf, Spring Security, JPA/Hibernate, MySQL, Maven.
No front-end framework; the only third-party browser library is Leaflet, used for the maps.

---

## 1. Running it

1. Start MySQL. The database `careplus_db` is created automatically on first run.
2. In Eclipse: right-click the project → **Maven → Update Project**, then **Run As → Spring Boot App**.
3. Open `http://localhost:8080`.

Hibernate builds the tables from the entities (`ddl-auto=update`), so no SQL script has to be run.
`database/migration-2026-11-enhancements.sql` is there only for managing the schema by hand.

Demo logins, all with the password `Demo@1234`:

| Role | Email |
|---|---|
| Patient | patient@careplus.demo |
| Doctor | priya.deshmukh@careplus.demo |
| Admin | admin@careplus.demo |
| Front desk | staff@careplus.demo |
| Laboratory | lab@careplus.demo |
| Pharmacy | pharmacy@careplus.demo |

---

## 2. What was built in this round (Phases 1-11)

| Phase | Delivered |
|---|---|
| 1 | Audit of the existing project and a backup (`PulseCare-Backups\PulseCare-Enhanced-before-phase2.zip`) |
| 2 | Smart Hospital Explorer: interactive floor plan, department search, voice search, fictional map |
| 3 | Premium motion interface: animated hero, scroll animations, SVG care-journey illustration |
| 4 | Role-based redirects and a fix so a blocked link no longer lands on an error page |
| 5 | Sidebar collapses to an icon rail with tooltips, a working bottom arrow, mobile drawer |
| 6 | Registration validation, including a phone rule that counts digits rather than characters |
| 7 | Real rejection of appointment requests, and admin approve/reject for delayed requests |
| 8 | Database and security review, plus a Content-Security-Policy (`database\SCHEMA_SECURITY_REVIEW.md`) |
| 9 | Responsive fixes checked at 320, 390, 768, 1024 and 1366 px |
| 10 | 30-item manual test checklist (`TEST_CHECKLIST.md`) |
| 11 | This guide |

45 files changed: 11 new Java classes and templates, 6 new stylesheets and scripts, 8 new test
classes and 3 new documents. No existing feature was removed. **93 automated tests pass.**

---

## 3. A 10-minute demo, in order

**1. The public site (1 min).** Open the home page. Scroll slowly: the heartbeat line animates, cards
fade in as they arrive, and the Book → Consult → Test → Dispense illustration draws itself.
*Say:* this is plain CSS and SVG with about 80 lines of JavaScript - no animation library - and all of
it switches off when the browser asks for reduced motion.

**2. Smart Hospital Explorer (2 min).** Click **Hospital Explorer**.
* Switch between the three floors.
* Click **Pharmacy**, then **Show route** - the walking path draws from reception.
* Type `where is the operation theatre` → it answers "second floor" and highlights the room.
* Click the microphone and say "pharmacy".
* Scroll to the map at the bottom.
*Say:* the search is keyword matching, not AI, and the page says so. The hospital is fictional and
every screen is labelled demonstration data.

**3. Booking and the approval workflow (3 min).** This is the strongest part - give it the most time.
* As the patient, book an appointment with Dr Priya Deshmukh. Status: **Pending**.
* Sign in as Dr Priya. Open the request and press **Reject this request** without a reason - it is
  refused. Add "Operating theatre list that morning" and reject.
* Back as the patient: the appointment is **Rejected** with the doctor's reason, and the slot is free
  to book again.
* Book once more, then sign in as the admin and open **Delayed Requests**. Press **Approve**.
*Say:* a rejection is deliberately different from a cancellation - the slot is released, any payment
is refunded, and both sides are notified. Doctors are reminded after 30 minutes and 2 hours, and
after 4 hours the request is escalated to the admin, who can decide on the doctor's behalf. Nothing
is ever decided automatically.

**4. Roles and security (2 min).** While signed in as the patient, type `/admin/dashboard` in the
address bar → access denied. Then sign out, open `/admin/dashboard`, and sign in as the patient →
you land on the patient dashboard rather than an error page.
*Say:* access is enforced on the server in two layers - URL rules per role area and 34 checks on
individual pages - so hiding a menu item is never the only protection. One patient cannot open
another patient's record, prescription or lab report, and a doctor only sees patients they actually
have an appointment with.

**5. Interface details (1 min).** Press **Collapse** at the bottom of the sidebar: it becomes an icon
rail with tooltips, and the choice is remembered. Then narrow the browser window to phone size: the
sidebar becomes a drawer and nothing scrolls sideways.

**6. Close (1 min).** Open `TEST_CHECKLIST.md` and `database\SCHEMA_SECURITY_REVIEW.md`.
*Say:* 93 automated tests pass, there is a 30-item manual checklist, and the security review lists
both what was verified and the limitations that were left in deliberately.

---

## 4. Likely questions, and honest answers

**Is the hospital real?** No. PulseCare Multispeciality Hospital is invented for the project, and
every floor, room, route and the map marker is demonstration data, labelled as such on the page.

**Is the search AI?** No. The query is normalised and compared against a keyword list for each
department, and the longest match wins - that is why "operation theatre" beats "theatre". The page
states this under the search box.

**How does voice search work?** Through the browser's own Web Speech API, so nothing is sent to a
server of ours. In a browser that does not support it the microphone button never appears.

**How are passwords stored?** BCrypt hashes at strength 12. No plaintext password is stored
anywhere, which the test suite checks.

**What stops one patient reading another's records?** A single rule in `CareTeamService`: the patient
themself, a doctor with a real appointment relationship, or an administrator. Every medical page and
every file download goes through it, and URLs use random UUIDs so records cannot be guessed by
counting.

**What would you fix with more time?** Four things, all written up in the security review: the
database password is in plain text in `application.properties` and connects as root; the demo
accounts are seeded by default; double booking is prevented in code but not by a database
constraint; and the inline scripts in the templates mean the Content-Security-Policy still has to
allow inline code.

**What are you least sure about?** The parts that depend on a network and a real browser: the map
tiles, the icon font, and voice search could not be exercised in the development sandbox, so those
were verified by running the application locally rather than by automated tests.

---

## 5. Where things are

```
PulseCare-Enhanced\
  TEST_CHECKLIST.md                      30 manual tests
  VIVA_DEMO_GUIDE.md                     this file
  CHANGELOG_IMPLEMENTATION.md            the earlier round of work
  database\
    SCHEMA_SECURITY_REVIEW.md            Phase 8 review
    migration-2026-11-enhancements.sql   optional manual schema script
    view-data.sql                        queries for inspecting the data
  src\main\java\...\service\HospitalExplorerService.java   floor plan data and keyword search
  src\main\java\...\controller\ExplorerController.java     the public Explorer pages
  src\main\resources\templates\explorer\index.html         the Explorer page
  src\main\resources\static\css\explorer.css, motion.css   Explorer styling, motion layer
  src\main\resources\static\js\explorer.js, motion.js      floor plan, search, motion
  src\test\java\...                                        93 automated tests
```

Backup of the project as it was before this round:
`C:\Users\TEJAS\Downloads\PulseCare-Backups\PulseCare-Enhanced-before-phase2.zip`
