We'll start with some sample data for you to use.  First, create the `animals` database using this command on the VM

  `curl -X PUT http://localhost:5984/animals`

Import the sample data by running this command on the VM in your home directory:

  `curl -H "Content-Type:application/json" -X POST http://localhost:5984/animals/_bulk_docs -d @sample-data/animalsdb/animalsdb.json`

1. Edit two of the animals to include a URL to an image of that animal.  Look at the revision numbers before and after you change the records.

2. Add another animal to the data set.
