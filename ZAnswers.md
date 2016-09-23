Example solutions to the various exercises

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
