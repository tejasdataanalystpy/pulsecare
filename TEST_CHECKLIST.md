# PulseCare - 30-item test checklist (Phase 10)

How to run: start the application, open `http://localhost:8080`. All demo accounts use the password
`Demo@1234`. Tick each row after you see the expected result yourself.

| Accounts | Email |
|---|---|
| Patient | patient@careplus.demo |
| Doctor | priya.deshmukh@careplus.demo |
| Admin | admin@careplus.demo |
| Front desk | staff@careplus.demo |
| Laboratory | lab@careplus.demo |
| Pharmacy | pharmacy@careplus.demo |

---

## A. Public site and Hospital Explorer (Phases 2 and 3)

| # | Test | Steps | Expected result | Pass |
|---|---|---|---|---|
| 1 | Home page loads | Open `/` | Hero with animated heartbeat line, no errors in the browser console (F12) | ☐ |
| 2 | Motion on scroll | Scroll the home page slowly | Cards fade in as they arrive; the Book → Consult → Test → Dispense path draws itself; the progress bar at the top fills | ☐ |
| 3 | Reduced motion respected | Turn on the operating system setting "reduce motion", reload `/` | No animation; the journey illustration is shown fully drawn | ☐ |
| 4 | Explorer is reachable | Click **Hospital Explorer** in the top menu | `/explorer` opens and is clearly labelled fictional demonstration data | ☐ |
| 5 | Floor switching | Click the **First floor** and **Second floor** tabs | The plan changes smoothly; only that floor's rooms are shown | ☐ |
| 6 | Department details | Click **Pharmacy** on the ground floor | The side panel shows its name, floor, hours and contact | ☐ |
| 7 | Sample route | With a department selected, press **Show route** | A yellow path draws from reception (or the lift lobby on upper floors) to that room | ☐ |
| 8 | Keyword search | Type `where is the operation theatre` and press Find | It answers "Operation theatres is on the second floor" and highlights it | ☐ |
| 9 | Search honesty | Read the line under the search box | It says the search is keyword matching, not AI | ☐ |
| 10 | Voice search | Click the microphone (Chrome or Edge), allow the microphone, say "pharmacy" | The spoken words appear in the box and the pharmacy is found. If the browser does not support it the button is hidden and a note explains why | ☐ |
| 11 | External map | Scroll to **Where is it?** | An OpenStreetMap map shows one marker whose popup says it is a fictional demo location | ☐ |

## B. Accounts, roles and access (Phases 4 and 6)

| # | Test | Steps | Expected result | Pass |
|---|---|---|---|---|
| 12 | Registration rejects bad input | On `/register` enter the name `Aarav123`, email `user@gmail`, phone of ten spaces | Each field is refused with its own message; nothing is saved | ☐ |
| 13 | Registration accepts good input | Register with a real-looking name, `yourname@example.com`, `9876543210`, password `Strong@123` | The account is created and you are sent to the login page | ☐ |
| 14 | Duplicate email | Register again with the same email | "An account with this email already exists" | ☐ |
| 15 | Each role lands on its own dashboard | Sign in as each of the six accounts in turn | Every role arrives at its own dashboard, never at someone else's | ☐ |
| 16 | Other areas are blocked | Signed in as the patient, type `/admin/dashboard` in the address bar | The access-denied page, not the admin dashboard | ☐ |
| 17 | Blocked link after login | Sign out, open `/admin/dashboard`, then sign in as the patient | You land on the patient dashboard, not an error page | ☐ |
| 18 | Another patient's data | Signed in as the patient, open an appointment URL belonging to another patient | Not found or access denied | ☐ |
| 19 | Sign out | Press Logout, then press the browser Back button | You cannot get back in; the login page is shown | ☐ |

## C. Appointments (Phase 7)

| # | Test | Steps | Expected result | Pass |
|---|---|---|---|---|
| 20 | Book an appointment | As the patient, Book Appointment → pick Dr Priya Deshmukh → a free slot → confirm | A reference number is shown and the status is Pending | ☐ |
| 21 | Slot is taken | Try to book the same doctor, day and time again | The slot is no longer offered | ☐ |
| 22 | Doctor approves | As Dr Priya, open the request and press **Confirm appointment** | Status becomes Confirmed and the patient gets a notification | ☐ |
| 23 | Doctor rejects with a reason | Book another request, then as the doctor open **Reject this request**, leave the reason blank | It refuses to submit without a reason | ☐ |
| 24 | Rejection works | Give a reason and reject | Status is a red **Rejected**; the patient sees the reason; the slot is free again | ☐ |
| 25 | Admin handles a delayed request | As the admin open **Delayed Requests** and press **Approve** on a pending row | It is confirmed, and both the patient and the doctor are notified | ☐ |
| 26 | Admin rejects | On another row press **Reject**, type a reason and confirm | Status is Rejected and both sides are notified | ☐ |
| 27 | Patient finds it again | As the patient open My Appointments → **Cancelled / rejected** | The rejected request is listed with its reason | ☐ |

## D. Interface, layout and records

| # | Test | Steps | Expected result | Pass |
|---|---|---|---|---|
| 28 | Sidebar collapses (Phase 5) | Signed in on a laptop, press **Collapse** at the bottom of the sidebar | It shrinks to a narrow icon rail, the page widens, hovering an icon shows its name, and the choice survives a reload | ☐ |
| 29 | Phone layout (Phase 9) | Narrow the window to about 390px, or use a phone | No page can be dragged sideways; the menu button opens a drawer; wide tables scroll inside their card | ☐ |
| 30 | Records flow end to end | As the doctor complete a consultation with notes, then sign in as that patient | The visit appears in Medical Records with the doctor's notes | ☐ |

---

## Automated tests

`mvn test` runs 93 automated tests covering the same ground at service and controller level:
appointment booking and rejection, role access, registration validation, the Explorer search rules,
the security headers and cross-patient access. All 93 pass.
