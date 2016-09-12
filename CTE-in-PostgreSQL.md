# Common Table Expressions in PostgreSQL

For this example, we'll use the [pagila](https://www.postgresql.org/ftp/projects/pgFoundry/dbsamples/pagila/) sample dataset (an adaptation of the MySQL Sakila one).

Get set up

1. Create a new database called Pagila and import the data into it

  `sudo -u postgres psql pagila < /path/to/pagila-schema.sql`

  `sudo -u postgres psql pagila < /path/to/pagila-insert-data.sql`

Let's write some SQL

2. Write a query which produces a list of city names and which country name they appear in

3. Building on the query you just wrote, use it as a common table expression to produce a list of first-line-of-address entries, with city and country columns, using a single join.


