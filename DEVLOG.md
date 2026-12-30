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
started it, temporarily set `pg_hba.conf` to `trust` to reset the password, then restored `scram-sha-256`.
**Stuck on / questions:** Should I have the Postgres service automatically start on Windows start up or manually start it each time I work on the Project?
**Next:** Complete SQLBolt lessons 1-12 (#3)

## 2026-12-16 (Wed) – Week 1

**Ticket:** #3 Complete SQLBolt lessons 1-12
**Built:** Completed SQLBolt lessons 1-5.
**Learned:** Learned the basics of SQL queries; this included SELECT and FROM to pull from specific tables and columns; then filtering results
with WHERE, ordering results with ORDER BY, and finally limiting and offsetting results with LIMIT and OFFSET.
**Stuck on / questions:** Learned pulling from one Table, how do I use queries to pull from Multiple Tables in a database?
**Next:** Complete SQLBolt lessons 6-12 (#3)

## 2026-12-17 to 2026-12-29 – Week 1 (holiday weeks; entry written Dec 29)

**Ticket:** #3 Complete SQLBolt lessons 1-12
**Built:** Completed SQLBolt lessons 6-12, finishing ticket #3.
**Learned:** Answered my question from lesson 5: JOINs pull data from multiple tables by matching a key column, e.g. `JOIN equipment ON incidents.equipment_id = equipment.id`. INNER JOIN keeps only rows that match in both tables; LEFT JOIN keeps every row from the left table and fills missing matches with NULL. Checked for missing values with `IS NULL` / `IS NOT NULL`, did math and renamed columns with expressions and `AS`, summarized data with aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), grouped results with `GROUP BY`, and filtered groups with `HAVING`. Lesson 12 covered the order a query actually runs in: FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT/OFFSET, which explains why WHERE can't use an aggregate but HAVING can.
**Stuck on / questions:** When to use INNER JOIN vs LEFT JOIN. Example from FieldOps: listing all equipment with their incident counts needs a LEFT JOIN, or equipment with zero incidents disappears from the results.
**Answered:** Set the Postgres service to Automatic, so it starts with Windows and I don't have to start it before each session.
**Next:** Write REQUIREMENTS.md user stories (#4)
