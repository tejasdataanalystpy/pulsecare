# PulseCare - single-hospital audit

Question asked: *is this application genuinely built for one hospital?*
Answer: **it is now.** It was not completely, and this document lists everything that was found,
what changed, and what was deliberately left alone.

---

## 1. What was found

| Where | What it was | Verdict |
|---|---|---|
| `hospitals` table / `Hospital` entity | One row per hospital, with name, city, address, phone, location and accessibility details | **Kept.** One row is exactly what a single-hospital system needs, and doctors, staff and records point at it. Dropping it would delete those links. |
| Demo data | Seeded **three** hospitals (Pune, Mumbai, Bengaluru) and spread the demo doctors across them | **Fixed.** A fresh database now seeds one hospital and every doctor belongs to it. |
| Admin → Settings | "Add hospital" button, a list of hospitals, and an activate/deactivate switch per hospital | **Fixed.** The page now edits this hospital's details only. Adding a second hospital is refused in the service layer, not only hidden in the page. |
| Admin → add doctor | Drop-down to pick which hospital the doctor works at | **Fixed.** Shows the single hospital as fixed text. |
| Admin → add staff user | The same drop-down for front-desk, laboratory and pharmacy accounts | **Fixed.** Same treatment. |
| `/accessibility` | Listed hospitals to choose from, with a map of several markers | **Fixed.** Goes straight to this hospital's page. |
| `/admin/accessibility` | A list of hospitals to manage | **Fixed.** Goes straight to this hospital when only one exists. |
| `Doctor.hospital`, `Staff.hospital`, `MedicalRecord.hospital` | Foreign keys to `hospitals` | **Kept.** These are what connect staff and records *to* the hospital. They are not multi-tenancy: with one row they simply all point to the same place. |
| `HospitalFacility`, `HospitalFloor` | Accessibility facilities and floors, keyed by hospital | **Kept**, same reasoning. |
| `HospitalProfile` (branding) | Name, address, phone and services shown across the whole site | **Kept.** This is the single hospital identity, and it was already used everywhere. |
| Hospital Explorer and the 360° model | Both describe one invented hospital | **Correct already.** No change needed. |
| Hospital registration / sign-up, hospital switcher, tenant id, branch | Searched for; **none exist** | Nothing to remove. |

## 2. What was changed

* `DataInitializer` - seeds one hospital; the demo doctors all belong to it.
* `AdminServiceImpl.saveHospital` - refuses to create a second hospital
  ("PulseCare manages a single hospital. Edit the existing hospital instead of adding another").
  Editing the existing one still works, so nothing recorded is lost.
* `admin/settings.html` - no "Add hospital" button, no activate/deactivate switch, heading is now
  "Hospital details".
* `admin/doctor-form.html` and `admin/users.html` - the hospital drop-down is replaced by the single
  hospital shown read-only, still submitted so existing links keep working.
* `AccessibilityController` and `AdminAccessibilityController` - with one hospital there is nothing
  to choose, so both go straight to its page.
* `AccessibilityService.primary()` - new: returns the PulseCare row, or the first active hospital.

## 3. What was deliberately **not** done

* **No table was dropped and no row was deleted.** If your database still holds the two extra demo
  hospitals from before, they stay, with their doctors and records intact. They are simply never
  offered as a choice again, and `primary()` always resolves to PulseCare.
* **The `hospital_id` columns stay.** Removing them would mean rewriting `Doctor`, `Staff` and
  `MedicalRecord` and migrating live data, for no behavioural gain.
* If you want a perfectly clean single-hospital database, deactivate the extra rows by hand after
  checking that nothing you care about points at them. That is a data decision, so it was left to you.

## 4. How this was verified

* 107 automated tests pass, including a new one that confirms an administrator can edit this
  hospital's details but **cannot** create a second one, and that the hospital count does not change.
* The accessibility entry points were checked for every role: each one lands on this hospital.
* The six role dashboards, the Explorer and the admin pages were opened in a browser with no errors.
