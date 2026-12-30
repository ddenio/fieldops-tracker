# FieldOps Tracker – Requirements

FieldOps Tracker is an internal web app that lets a field team track equipment, report incidents (failures or problems), and follow each incident until it is resolved.

This file lists the user stories the first release must satisfy. Each story has acceptance criteria: the specific conditions that must be true before the story counts as done.

---

## Users and roles

| Role | Who they are | What they can do |
| --- | --- | --- |
| **Field user** | Engineers and technicians who use the equipment | View equipment, report incidents, post updates, resolve incidents |
| **Admin** | Team lead or equipment coordinator | Everything a field user can do, plus manage equipment and user accounts |

There is no public sign-up. Only an admin can create accounts.

---

## User stories

### Accounts and access

**US-01 – Log in and out**
As a **field user**, I can log in with my email and password so that only authorized people can see and change equipment data.

- [ ] Every page except the login page requires a logged-in user.
- [ ] A wrong email or password shows one generic message ("Invalid email or password") that doesn't reveal which one was wrong.
- [ ] Passwords are stored hashed, never in plain text.
- [ ] Logging out ends the session, and the back button doesn't show protected pages afterward.

**US-02 – Create user accounts**
As an **admin**, I can create accounts for new team members and choose their role so that I control who has access and what they can do.

- [ ] The form requires name, email, password, and role (admin or field user).
- [ ] Email must be unique; a duplicate shows a clear error.
- [ ] Field users cannot see or reach this page; trying the URL directly returns a "not authorized" page.

### Equipment

**US-03 – Browse and search equipment**
As a **field user**, I can see a list of all equipment and search or filter it so that I can quickly find a tool and check whether it's available.

- [ ] The list shows name, serial number, type, location, and status for each item.
- [ ] I can search by name or serial number.
- [ ] I can filter by status (active, in repair, retired) and by location.
- [ ] Retired equipment is hidden by default but can be shown with the status filter.

**US-04 – View equipment details and history**
As a **field user**, I can open a piece of equipment and see its full incident history so that I know whether it has a record of failures before I send it to a job.

- [ ] The detail page shows all of the equipment's fields.
- [ ] It lists every incident for that equipment, newest first, with title, severity, status, and date.
- [ ] Each incident links to its own detail page.

**US-05 – Add and edit equipment**
As an **admin**, I can add new equipment and edit existing equipment so that the inventory stays accurate as tools are bought, moved, or repaired.

- [ ] Name, serial number, type, and location are required.
- [ ] Serial number must be unique; a duplicate shows a clear error.
- [ ] Invalid input re-displays the form with my entries kept and the errors explained.
- [ ] Field users can't add or edit equipment.

**US-06 – Retire equipment**
As an **admin**, I can retire equipment that is no longer in service so that it stops appearing as available, while its incident history is kept.

- [ ] Retiring sets the status to "retired"; the record is never deleted.
- [ ] Retired equipment can't have new incidents reported against it.
- [ ] Its past incidents remain visible on its detail page.

### Incidents

**US-07 – Report an incident**
As a **field user**, I can report an incident against a piece of equipment so that the problem is recorded and the team knows about it right away.

- [ ] The form requires a title, description, and severity (low, medium, high).
- [ ] The reporter and the date and time are recorded automatically.
- [ ] New incidents start with the status "open."
- [ ] I can start a report from the equipment's detail page, with that equipment already selected.

**US-08 – Post updates on an incident**
As a **field user**, I can add an update to an incident so that everyone can follow what has been tried and what's happening next.

- [ ] An update requires a note.
- [ ] The author and the date and time are recorded automatically.
- [ ] Updates appear on the incident's page in order, oldest first, so they read like a timeline.
- [ ] Posting the first update moves an "open" incident to "in progress."

**US-09 – Resolve an incident**
As a **field user**, I can mark an incident resolved with a closing note so that the team knows the equipment is back in service and how it was fixed.

- [ ] Resolving requires a closing note, saved as the final update.
- [ ] The resolved date and time are recorded automatically.
- [ ] Resolved incidents drop off the open-incidents list but stay in the equipment's history.

### Dashboard

**US-10 – See status at a glance**
As a **field user**, I can open a dashboard when I log in so that I see what needs attention without searching for it.

- [ ] It shows the number of open incidents, with high-severity ones highlighted.
- [ ] It shows how many pieces of equipment are active, in repair, and retired.
- [ ] It lists the 5 most recent open incidents, each linking to its detail page.
- [ ] It shows a chart (Chart.js) of incidents reported per month.

---

## Non-functional requirements

These apply to the whole app, not to one story.

- **Security:** parameterized SQL queries everywhere, security headers (`helmet`), rate limiting on login, CSRF protection on forms, secure HTTP-only session cookies, and secrets stored only in environment variables.
- **Usability:** pages work on a phone screen, forms explain errors in plain language, and every page has clear navigation.
- **Reliability:** friendly 404 and 500 error pages instead of crashes or stack traces.
- **Deployment:** the app runs in the cloud (Render) with a hosted PostgreSQL database.

---

## Out of scope for the first release

- Public sign-up or password reset by email
- File or photo attachments on incidents
- Email or text notifications
- Editing or deleting updates after they're posted
- Reopening a resolved incident

---

## How the stories map to the database

| Table | Stories that use it |
| --- | --- |
| `users` | US-01, US-02, US-07, US-08 |
| `equipment` | US-03, US-04, US-05, US-06, US-10 |
| `incidents` | US-04, US-07, US-09, US-10 |
| `incident_updates` | US-08, US-09 |
