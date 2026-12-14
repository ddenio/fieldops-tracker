# FieldOps Tracker – Dev Log

## 2026-12-13 (Sun) – Week 1

**Ticket:** #1 Set up local development environment
**Built:** Installed and verified Node.js, npm, Git, VS Code, and PostgreSQL 16.
**Learned:** Learned how to start/run psql/Postgres service on a Windows Machine.
**Stuck on / questions:** Should I have the Postgres service automatically start on Windows start up or manually start it each time I work on the Project?
**Next:** Set up the Bug Log Templates (#2)

**Ticket:** #2 Set up Bug Log Template
**Built:** Completed the set up for my Bug Log Template, added first entry.
**Learned:** Learned why my psql wasnt recognized by windows, had to put its 'bin' folder onto PATH set the service to Automatic and
started it, temporarily set `pg_hba.conf` to `trust` to reset the password, then restored `scram
sha-256`.
**Stuck on / questions:** Should I have the Postgres service automatically start on Windows start up or manually start it each time I work on the Project?
**Next:** Complete SQLBolt lessons 1-12 (#3)
