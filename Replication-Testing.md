Replication tested between:

* PouchDB in the browser

* CouchDB running as localhost

* Cloudant cloud-based server

##### Test 1 #####

The replication is tiered, so that PouchDB communicates only with CouchDB, and CouchDB communicates only with Cloudant.

##### Test 2 #####

The replication is flattened, so that PouchDB communicates both ways with both CouchDB and Cloudant.

