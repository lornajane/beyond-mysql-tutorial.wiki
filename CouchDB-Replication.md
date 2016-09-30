CouchDB has excellent replication and conflict management features.  Try them by:

1. Creating another couchdb instance (look up the installation instructions for your host system or spin up a Cloudant instance)

2. Replicate the animals database to the new instance (bearing in mind if you install on the host, the host can access the couchDB on the VM on port 5959) using the `_replicate` endpoint in CouchDB http://guide.couchdb.org/draft/replication.html

3. Make changes to one of the animals documents on BOTH instances.  What happens when you replicate again?
