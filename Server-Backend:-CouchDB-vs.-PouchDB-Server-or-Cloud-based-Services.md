The client (in-browser) database will be PouchDB.

PouchDB *requires* a CouchDB-compatible API to communicate with. This constraint sharply restricts the choice of servers for PouchDB.

* Cloudant

* CouchBase

* PouchDB-serve

* CouchDB


##### [Cloudant](https://cloudant.com/) #####

Cloud-based storage with a CouchDB-compatible interface, from an IBM subsidiary.

Customers include Microsoft, IBM, Adobe, Samsung, DHL, Expedia, Pearson, and Akamai.

For an extra charge, users can obtain access to IBM's full suite of reporting, analytics, and data management tools.


##### [CouchBase](http://www.couchbase.com/) #####

Cloud-based storage with a CouchDB-compatible interface, from an IBM subsidiary.

Customers include GE, LinkedIn, Marriott, PayPal, Cox Automotive, eBay, Gannett, Symantec, and DirecTV.

"See how Amadeus achieved 2.6M operations per second after replacing MySQL and memcached."

##### [PouchDB-server](https://github.com/pouchdb/pouchdb-server) #####

The good news: "pouchdb-server is a simple Node.js server that presents a simple REST API, which mimics that of CouchDB, on top of PouchDB. Among other things, this allows users to replicate IndexedDB stores to LevelDB, or to spin up a quick and dirty drop-in replacement for CouchDB to get things moving quickly."

The bad news: "pouchdb-server currently supports an experimental version of CouchDB's Fauxton. Fauxton, the successor to CouchDB's original Futon, is a simple web UI for interacting with your databases."

Since Citrus will be used to write production systems, we want to avoid anything that is "experimental". This rules out PouchDB-server for most of our use cases, though it may still be an option in some cases.

##### [CouchDB](http://couchdb.apache.org/) #####

Citrus will use CouchDB by default. CouchDB is FOSS software that can be hosted on onsite servers. CouchDB can be used instead of or in addition to cloud-based servers such as Cloudant and CouchBase.

"CouchDB is a database that completely embraces the web. Store your data with JSON documents. Access your documents and query your indexes with your web browser, via HTTP. Index, combine, and transform your documents with JavaScript. CouchDB works well with modern web and mobile apps. You can even serve web apps directly out of CouchDB. And you can distribute your data, or your apps, efficiently using CouchDB’s incremental replication. CouchDB supports master-master setups with automatic conflict detection.

CouchDB comes with a suite of features, such as on-the-fly document transformation and real-time change notifications, that makes web app development a breeze. It even comes with an easy to use web administration console. You guessed it, served up directly out of CouchDB! We care a lot about distributed scaling. CouchDB is highly available and partition tolerant, but is also eventually consistent. And we care a lot about your data. CouchDB has a fault-tolerant storage engine that puts the safety of your data first."

