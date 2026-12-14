# FieldOps Tracker – Bug Log

Problems I hit while building, how I diagnosed them, and what fixed them.

---

## Bug 1: psql not recognized / couldn't connect to PostgreSQL

**Date:** 2026-12-13
**Symptom:** `psql` was "not recognized" in the terminal; after fixing that, connection to
localhost:5432 was refused.
**Investigation:** - Confirmed Postgres 16 was installed but its `bin` folder wasn't on PATH. - After adding it, checked Windows Services and found the PostgreSQL service stopped and
disabled. - Couldn't log in because I'd forgotten the `postgres` password.
**Fix:** Added `C:\Program Files\PostgreSQL\16\bin` to PATH, set the service to Automatic and
started it, temporarily set `pg_hba.conf` to `trust` to reset the password, then restored `scram
sha-256`.
**Lesson:** `pg_hba.conf` controls how clients authenticate; never leave it on `trust`. Check the
service is running before debugging the connection.
