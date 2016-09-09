# Lorna's PostgreSQL Cheatsheet

Check who you are logged in as `\conninfo`

Show databases `select datname from pg_database`

Select DB `\connect pagila`  (also \c as shorthand)

Show tables: `\dt`

Describe table `\d+ [tablename]`

Turn things on with `enable extension hstore` and/or `create extension uuid-ossp`

