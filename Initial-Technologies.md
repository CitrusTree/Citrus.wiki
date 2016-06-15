This document lists the technologies that will be used by the Citrus project and provides a rationalization for each.

This is a work-in-progress. We will continually look for new technologies that will allow us to maximize the capabilities of Citrus while minimizing the amount of work Citrus developers need to do.

The focus here will be on those technologies that will be used to create the initial releases, including and especially the MVP.


* [*Julia:*](http://julialang.org/) Server-side programming language

  * Has full macro capabilities that make it easy to generate code.

  * Elegant syntax.

  * Extremely fast.

  * Significant acceptance in scientific and engineering circles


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

  * Google is the creator of the Polymer web component technology. Chrome can be expected to take the lead on Polymer support in browsers.


* [*HTTPS*](https://tools.ietf.org/html/rfc2818): Secure network communications


* [*WebSockets:*](https://tools.ietf.org/html/rfc6455) Bi-directional Communication Between Servers and Clients

  * WebSockets is used by Escher to communicate between the client and the server.

  * WebSockets in Citrus will use the encrypted (wss) protocol by default rather than the unencrypted (ws) protocol.


* [Server-sent events (SSEs):](https://www.w3.org/TR/eventsource/)

  * SSEs are a technique whereby servers can initiate data transmission to browser clients. Once an initial connection has been established, an event stream remains open until closed by the client. SSEs are sent over traditional HTTP and have a variety of features that WebSockets lack by design such as automatic reconnection, event IDs, and the ability to send arbitrary events.

* [Data transport (XML, JSON and Ajax)]

  * Requests to the server typically result in either raw data (e.g., XML or JSON), or new HTML being returned. In the case where HTML is returned by the server, JavaScript on the client updates a partial area of the DOM (Document Object Model). When raw data is returned, often a client-side JavaScript process (and in the case of JSON, a template) is used to translate the raw data into HTML, which is then used to update a partial area of the DOM.

##### Putting the Pieces Together #####

The Citrus application is intended to generate Single-Page (Web) Applications (SPAs). This type of web application gives a faster, more responsive user experience and reduces network bandwidth (since non-data components are typically loaded only once), which is especially useful when the client and server are geographically separate.

Applications are coded using the Escher Web UI framework for the Julia programming language.

Citrus will be built around the Community Edition of CouchBase, although users are free to upgrade to CouchBase Enterprise Edition. This highlights one of the advantages of CouchBase over other CouchDB-compatible databases (CCDs): it comes in a FOSS edition, a Community Edition, and a commercial Enterprise Edition. None of the other CCDs have this range of licensing  options.

Database access with CouchBase will be done using N1QL, a powerful query language not available with the CCDs. This greatly simplifies database querying and manipulation.

CouchBase databases will typically sit behind nginx web servers. This will provide security and web access for both users and admins.

