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

##### CouchDB #####

Citrus will use CouchDB by default.

