> "[PouchDB](https://pouchdb.com/) is an open-source JavaScript database inspired by Apache CouchDB that is designed to run well within the browser.

> PouchDB was created to help web developers build applications that work as well offline as they do online.
> It enables applications to store data locally while offline, then synchronize it with CouchDB and compatible servers when the application is back online, keeping the user's data in sync no matter where they next login."

> [PouchDB](https://pouchdb.com/)

PouchDB can interface to Julia using [a PouchDB adapter for Python](https://pouchdb.com/external.html#framework_adapters).

PouchDB is only 46KB gzipped in the browser, and it works with recent versions of Chrome, Firefox, IE, Safari, Opera, and NodeJS.

Being able to edit project deliverables in the browser and then sync them easily with other repositories is central to our vision for Citrus. 

PouchDB comes with an [excellent tutorial](https://pouchdb.com/getting-started.html) that shows how to use it in creating the classic ToDo app.

PouchDB also has a CouchDB-compatible server version called [PouchDB-server](https://github.com/pouchdb/pouchdb-server), which runs on NodeJS.

#### [Easy User Authentication For PouchDB](https://github.com/nolanlawson/pouchdb-authentication)

#### Fauxton

"pouchdb-server currently supports an experimental version of CouchDB's Fauxton. Fauxton, the successor to CouchDB's original Futon, is a simple web UI for interacting with your databases. With your server running, navigate to /_utils to check it out!" [See here for more.](https://github.com/pouchdb/pouchdb-server#fauxton)

Polymer Component for PouchDB

> "The [Polymer app-pouchdb component](https://www.polymer-project.org/1.0/toolbox/app-storage) contains elements for PouchDB document access, database querying, synchronization across local and remote databases and even user authentication with a remote CouchDB instance. Since PouchDB can automatically synchronize data with a local IndexedDB database, it has never been easier to add offline-first data access to your progressive web app."