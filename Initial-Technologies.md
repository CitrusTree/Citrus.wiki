This document lists the technologies that will be used by the Citrus project and provides a rationalization for each.

This is a work-in-progress. This list will be revised as new FOSS libraries are created and modified and new realizations about them are made.

The focus here will be on those technologies that will be used to create the initial releases, including and especially the MVP.


* [*Julia:*](http://julialang.org/) Server-side programming language

  * Has full macro capabilities that make it easy to generate code.

  * Elegant syntax.

  * Extremely fast.

  * Major buy in among scientific and engineering groups


* [*Sibilant:*](https://sibilant.org/) Client-side code generation language

  * A Lisp for JavaScript under active expansion

  * Each client-side Citrus component will have a corresponding Sibilant form

  * JavaScript code generation will then simply amount to calling the underlying form (for functions and special forms) or generating JavaScript (for macro forms)


* [CouchBase: Server-Side Database](https://github.com/CitrusTree/Citrus/wiki/CouchBase)


* [*PouchDB:*](https://pouchdb.com/) Client-Side Database

  * Syncs easily with CouchBase and any other CouchDB-compatible database service


* [*N1QL*](http://query.pub.couchbase.com/tutorial/#index): Database Query and Modification Language for CouchBase

  * The most powerful query language for CouchBase and possibly for NoSQL databases


* [*nginx:*](http://nginx.org/) Web Server

  * This will provide the SSL/TLS capabilities that are not built into the FOSS version of CouchBase


* [*Polymer Web Components*](https://www.polymer-project.org/1.0/)

* [*app-pouchdb:*](https://github.com/PolymerElements/app-pouchdb) Polymer Element for Working With PouchDB

* [jQuery:](https://jquery.com/) JavaScript Utilities

* [*Chrome:*](https://www.google.com/chrome/browser/desktop/index.html) Web Browser

  * The most advanced browser on the market today

  * Google is the creator of the Polymer web component technology


* [*HTTPS*](https://tools.ietf.org/html/rfc2818): Secure network communications


* WebSockets: Bi-directional Communication Between Servers and Clients

* [Server-sent events (SSEs):](https://www.w3.org/TR/eventsource/)

  * SSEs are a technique whereby servers can initiate data transmission to browser clients. Once an initial connection has been established, an event stream remains open until closed by the client. SSEs are sent over traditional HTTP and have a variety of features that WebSockets lack by design such as automatic reconnection, event IDs, and the ability to send arbitrary events.


##### Putting the Pieces Together #####

The Citrus application is intended to generate Single-Page (Web) Applications (SPAs). This type of web application gives a faster, more responsive user experience and reduces network bandwidth (since non-data components are typically loaded only once), which is especially useful when the client and server are geographically separate.

Citrus will be built around the Community Edition of CouchBase, although users are free to upgrade to CouchBase Enterprise Edition. This highlights one of the advantages of CouchBase over other CouchDB-compatible databases (CCDs): it comes in a FOSS edition, a Community Edition, and a commercial Enterprise Edition. None of the other CCDs have this range of licensing  options.

Database access with CouchBase will be done using N1QL, a powerful query language not available with the CCDs. This greatly simplifies database querying and manipulation.

CouchBase databases will typically sit behind nginx web servers. This will provide security and web access for both users and admins.