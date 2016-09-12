# Connect to CouchDB on the VM

Make HTTP calls to http://localhost:5984

From the host machine: http://192.168.121.9:5984

Use the web interface Fauxton, this isn't bundled with couchdb v1 so you need to start it:

  sudo systemctl start fauxton.service

Now wait 2 minutes (yes really, the first run is pretty slow) and you should see fauxton come up at http://192.168.121.9:8000
