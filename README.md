# FieldOps Tracker

A full-stack web app for tracking field equipment and the incidents that happen to it. Field users report failures, post updates until they're resolved, and see every piece of equipment and its history in one place. Admins manage equipment and users.

> **Status:** In active development (December 2026 – January 2027). Progress is tracked on the [project board](#roadmap).

**Live demo:** _coming soon_ · **Demo video:** _coming soon_

<!-- Add a screenshot here once the dashboard is built:
![FieldOps dashboard](docs/screenshot-dashboard.png)
-->

---

## Why I built this

Before software, I spent seven years as an MWD Field Engineer responsible for more than $1M in downhole tools. Tracking which tool was where, what failed, and what was done about it usually lived in spreadsheets, texts, and memory. FieldOps Tracker is the tool I wish we'd had: one place to see equipment status, log incidents, and keep a clear history of every fix.

---

## Features

**Planned for the first release**

- [ ] Log in / log out with role-based access (admin and field user)
- [ ] Dashboard with open-incident counts, equipment status, and an incidents-per-month chart
- [ ] Equipment list with search and filters (status, location)
- [ ] Equipment detail page with full incident history
- [ ] Create, edit, and retire equipment (admin only)
- [ ] Report an incident against a piece of equipment
- [ ] Add updates to an incident and mark it resolved
- [ ] Server-side form validation and friendly error pages

**Stretch goals**

- [ ] Pagination on long lists
- [ ] Export incidents to CSV
- [ ] Audit log of who changed what

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime / server | Node.js, Express |
| Database | PostgreSQL, queried with [`pg`](https://node-postgres.com/) using raw, parameterized SQL |
| Views | Server-rendered [Handlebars](https://github.com/express-handlebars/express-handlebars) templates |
| Authentication | Passport.js (local strategy), `express-session`, `bcrypt` |
| Front end | HTML, CSS, vanilla JavaScript, Chart.js |
| Testing | Jest, Supertest |
| Deployment | Render (web service + managed PostgreSQL) |

---

## Database schema

Four tables. Every incident belongs to one piece of equipment, and every update belongs to one incident.

```mermaid
erDiagram
    USERS ||--o{ INCIDENTS : reports
    USERS ||--o{ INCIDENT_UPDATES : writes
    EQUIPMENT ||--o{ INCIDENTS : has
    INCIDENTS ||--o{ INCIDENT_UPDATES : has

    USERS {
        int id PK
        text name
        text email
        text password_hash
        text role
        timestamp created_at
    }
    EQUIPMENT {
        int id PK
        text name
        text serial_number
        text type
        text location
        text status
        timestamp created_at
    }
    INCIDENTS {
        int id PK
        int equipment_id FK
        int reported_by FK
        text title
        text description
        text severity
        text status
        timestamp created_at
        timestamp resolved_at
    }
    INCIDENT_UPDATES {
        int id PK
        int incident_id FK
        int user_id FK
        text note
        timestamp created_at
    }
```

The full schema is in [`db/schema.sql`](db/schema.sql), and sample data is in [`db/seed.sql`](db/seed.sql).

---

## Design decisions

- **PostgreSQL instead of MongoDB.** The data is relational: incidents belong to equipment, and updates belong to incidents. Foreign keys enforce those links, and SQL joins make the reports easy to write.
- **Raw SQL with `pg` instead of an ORM.** Writing queries by hand keeps every query visible and makes it clear exactly what hits the database.
- **Server-rendered Handlebars instead of a React front end.** It's an internal tool with forms and lists. Server rendering keeps it simple, fast to load, and easy to secure.
- **Sessions instead of JWTs.** Session cookies are a natural fit for a server-rendered app and are easy to invalidate on logout.

_I'll add to this section as I make more decisions while building._

---

## Security

Planned protections (each will be checked off as it's implemented):

- [ ] Passwords hashed with `bcrypt`, never stored in plain text
- [ ] Parameterized SQL queries everywhere to prevent SQL injection
- [ ] Role-based route protection (admin-only actions)
- [ ] Security headers with `helmet`
- [ ] Rate limiting on the login route
- [ ] CSRF protection on all forms
- [ ] Secure, HTTP-only session cookies
- [ ] Secrets kept in environment variables, never committed

---

## Getting started (local setup)

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS)
- [PostgreSQL](https://www.postgresql.org/download/) 16 or later
- Git

### 1. Clone and install

```bash
git clone https://github.com/ddenio/fieldops-tracker.git
cd fieldops-tracker
npm install
```

### 2. Create the database

```bash
createdb -U postgres fieldops
psql -U postgres -d fieldops -f db/schema.sql
psql -U postgres -d fieldops -f db/seed.sql
```

### 3. Set environment variables

Copy `.env.example` to `.env` and fill in your values:

| Variable | Description | Example |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://postgres:yourpassword@localhost:5432/fieldops` |
| `SESSION_SECRET` | Long random string used to sign session cookies | `change-me-to-something-long-and-random` |
| `PORT` | Port the app runs on | `3000` |

### 4. Run it

```bash
npm run dev
```

Then open http://localhost:3000.

**Demo login** (from the seed data): _added once authentication is built_

---

## Project structure

```
fieldops-tracker/
├── db/
│   ├── schema.sql        # CREATE TABLE statements
│   ├── seed.sql          # Sample data
│   └── index.js          # Shared PostgreSQL connection pool
├── routes/               # Express route handlers
├── middleware/           # Auth checks, validation, error handling
├── views/
│   ├── layouts/          # Shared Handlebars layout
│   ├── partials/         # Header, nav, flash messages
│   └── *.hbs             # Page templates
├── public/               # CSS, client-side JS, images
├── tests/                # Jest + Supertest tests
├── REQUIREMENTS.md       # User stories
├── DEVLOG.md             # Daily build notes
├── BUGS.md               # Bugs found and how they were fixed
├── .env.example
└── app.js                # Express app entry point
```

_This will be updated to match the real structure as the project grows._

---

## How to use FieldOps

_A short guide for field users (logging in, reporting an incident, posting updates) will be added once the main features are built._

---

## Roadmap

Work is planned and tracked as GitHub Issues on the project board:

| Milestone | Focus |
| --- | --- |
| Week 1 | Requirements, page sketches, database design, SQL |
| Week 2 | Express + Handlebars pages, first deployment |
| Week 3 | Authentication, roles, security hardening, dashboard |
| Week 4 | Tests, documentation, user guide, demo video |

---

## Author

**Derin DeNio** · [LinkedIn](https://www.linkedin.com/in/derin-denio/) · [GitHub](https://github.com/ddenio)
