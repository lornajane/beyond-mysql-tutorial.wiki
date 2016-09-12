# Window Functions in PostgreSQL

Window functions allow us to calculate aggregate functions over different record sets and display them without "rolling up" the rows.

1. Look at the `film` table and write a query that selects the film's title, length and rating, ordered by film title.

2. Add a column for a count of how many films there are in the table with this rating.

3. Add columns for the average length of: 
 - all films
 - the films with this rating

Which rating of film is typically the shortest?
