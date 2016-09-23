To select and filter data, we create views in CouchDB.

1.  Create a view such that you can fetch only the records with a `class` property of `bird`, and do that.  Which animals are returned?

2.  Add the `include_docs` parameter to get the actual data for those matching documents

3.  Change your query (not your view) to include the flamingo as well

## Views with Aggregates

4. Create a view that emits the diet and class of the animal, with a value of min_weight.  Set the reduce function to "stats";

5. Run the view with `?group_level=1`.  If this is the answer, what was the question?

6. What other questions can this view answer?
