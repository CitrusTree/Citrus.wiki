This document lists the technologies that will be used by the Citrus project and provides a rationalization for each.

This is a work-in-progress. This list will be revised as new FOSS libraries are created and modified and new realizations about them are made.

The focus here will be on those technologies that will be used to create the initial releases, including and especially the MVP.

* [CouchBase: Database](https://github.com/CitrusTree/Citrus/wiki/CouchBase)

* N1QL: Database Query and Modification Technology (See CouchBase entry above)

  * The most powerful query language for CouchBase and possibly for NoSQL databases

* nginx: Web Server

  * This will provide the SSL/TLS capabilities that are not built into the FOSS version of CouchBase

* Julia: Server-side programming language

  * Has full macro capabilities that make it easy to generate code.

  * Elegant syntax.

  * Extremely fast.

  * Major buy in among scientific and engineering groups

* Sibilant: Client-side code generation language

  * A Lisp for JavaScript under active expansion

  * Each client-side Citrus component will have a corresponding Sibilant form

  * JavaScript code generation will then simply amount to calling the underlying form (for functions and special forms) or generating JavaScript (for macro forms)


##### Database: #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


##### #####


