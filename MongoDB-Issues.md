> When I query a database, I generally expect that it will return all the results that match my query. Recently, I was surprised to find that this isn’t always the case for MongoDB. Specifically, if a document is updated while the query is running, MongoDB may not return it from the query — even if it matches both before and after the update! If you use MongoDB, you should be aware of this subtle edge case and make sure your queries don’t fall victim to it...
> 
> Long story short…
> * This issue doesn’t affect queries that don’t use an index, such as queries that just look up a document by ID.
> * It doesn’t affect queries which explicitly do a single value equality match on all fields used in the index key.
> * It doesn’t affect queries that use indexes whose fields are never modified after the document is originally inserted.
> * But any other kind of MongoDB query can fail to include all the matching documents!
> 
> [MongoDB queries don’t always return all matching documents!](https://news.ycombinator.com/item?id=11857674)
