Example solutions to the various exercises

## PostgreSQL

CTE for countries and cities:

```sql
WITH citylist as (select ci.city_id, ci.city, co.country from city ci inner join country co using (country_id))
    select a.address, c.city, c.country from address a left join citylist c using (city_id);
```

Window Functions:


```sql
select title, length, rating from film order by title;
```

```sql
select title, length, rating, count(*) over (partition by rating) as rating_count from film order by title;
```

```sql
select title, length, rating, count(*) over (partition by rating) as rating_count, avg(length) over () avg_length_all, avg(length) over (partition by rating) as avg_length_rating from film order by avg_length_rating;
```

## Redis

Run `redis-cli` from inside the VM

```
set counter 1

keys *

get counter
```

Working with the counter

```
set counter 1

incr counter

expire counter 15

incr counter
incr counter
...
incr counter
```

If you increment a value that isn't there (because it expired), Redis will just create the value and set it to 1.

```
zadd stuff 1 a
zadd stuff 3 b
zadd stuff 5 c
zrevrange stuff 0 0
zadd stuff 6 d
zrevrange stuff 0 0
```

## CouchDB

Updating a record (fix the URL and rev yourself)

`curl -v -X PUT 'http://localhost:5984/animals/flamingo' -d '{"_rev":"1-3e2b6df65dc4c357bafd288a51c835e3","min_weight":1,"min_length":1.1999999999999999556,"max_weight":2.7999999999999998224,"max_length":1.4499999999999999556,"wiki_page":"https://en.wikipedia.org/wiki/American_flamingo","class":"aves","diet":"omnivore","img":"https://www.flickr.com/photos/lornajane/3668551040/"}'`

Species view, map function:

```
function (doc) {
  emit(doc.class, doc);
}
```

http://localhost:5984/animals/_design/filter/_view/species?include_docs=true&keys=["bird","aves"]

`curl 'http://localhost:5984/animals/_design/filter/_view/species?include_docs=true&keys=\["bird","aves"\]'`


Weights view, map function:

```
function (doc) {
  value = 0;
  if(doc.max_length) {
    value = doc.max_length;
  }
  emit([doc.diet, doc.class], value);
}
```

`curl http://localhost:5984/animals/_design/summary/_view/weights?group_level=1`

Replication (against installation on the host, command run from host)

`url -X POST -H "Content-Type: application/json" http://localhost:5984/_replicate -d '{"source": "http://localhost:5959/animals", "target": "animals"}'`
