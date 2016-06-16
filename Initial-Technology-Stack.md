This document lists the technologies that will be used by the Citrus project and provides a rationalization for each.

This is a work-in-progress. We will continually look for new technologies that will allow us to maximize the capabilities of Citrus while minimizing the amount of work Citrus developers need to do.

The focus here will be on those technologies that will be used to create the initial releases, including and especially the MVP.


* [*Julia:*](http://julialang.org/) Server-side programming language

  * Has full macro capabilities that make it easy to generate code.

  * Elegant syntax.

  * Extremely fast.

  * Significant acceptance in scientific and engineering circles


* [*CouchBase:*](https://github.com/CitrusTree/Citrus/wiki/CouchBase) Server-Side Database


* [*PouchDB:*](https://pouchdb.com/) Client-Side Database

  * Syncs easily with CouchBase and any other CouchDB-compatible database service


* [*N1QL*](http://query.pub.couchbase.com/tutorial/#index): Database Query and Modification Language for CouchBase

  * The most powerful query language for CouchBase and possibly for NoSQL databases


* [*nginx:*](http://nginx.org/) Web Server

  * This will provide the SSL/TLS capabilities that are not built into the FOSS version of CouchBase


* [*Polymer Web Components*](https://www.polymer-project.org/1.0/)

  * [*app-pouchdb:*](https://github.com/PolymerElements/app-pouchdb) Polymer Element for Working With PouchDB


* [*jQuery:*](https://jquery.com/) JavaScript Utilities


* [*Chrome:*](https://www.google.com/chrome/browser/desktop/index.html) Web Browser

  * As of June, 2016, Chrome and Opera are the only browsers [fully supporting Web Components](http://caniuse.com/#search=components)

  * Google is the creator of the Polymer web component technology. Chrome can be expected to lead Polymer support in browsers.


* [*HTTPS*](https://tools.ietf.org/html/rfc2818): Secure network communications


* [*WebSockets:*](https://tools.ietf.org/html/rfc6455) Bi-directional Communication Between Servers and Clients

  * WebSockets is used by Escher to communicate between the client and the server.

  * WebSockets in Citrus will use the encrypted (wss) protocol by default rather than the unencrypted (ws) protocol.


* [*Server-Sent Events (SSEs):*](https://www.w3.org/TR/eventsource/)

  * SSEs are a technique whereby servers can initiate data transmission to browser clients. Once an initial connection has been established, an event stream remains open until closed by the client. SSEs are sent over traditional HTTP and have a variety of features that WebSockets lack by design such as automatic reconnection, event IDs, and the ability to send arbitrary events.

* [*Patchwork Server-Side DOM:*](https://github.com/shashi/Patchwork.jl)

  * Escher uses the Patchwork virtual DOM to construct web UIs. Patchwork works by constructing and maintaining a virtual DOM on the server. When the user makes a change to the UI in the browser, data about that change is transmitted to the server over WebSockets to the Patchwork library. The change data is used to create new DOM elements. These are then compared to the current virtual DOM using Patchworks *diff* function. The difference is then sent over the WebSockets connection to the browser, which updates its DOM, changing the web page that the user sees.

  * Requests to the server result in JSON being returned. When raw data is returned, a client-side JavaScript process and a template are used to translate the JSON data into HTML, which is then used to update a partial area of the DOM.

  * Since all DOM manipulation is done on the server in Julia, the developers never need to use another language besides Julia. This eliminates the need to ever use HTML, CSS, and JavaScript directly. However, the Patchwork *Elem* function creates HTML elements using the same styling data used by CSS. Note however that this can still eliminate some of the complexity of HTML and CSS. See [*virtual-dom*](https://github.com/Matt-Esch/virtual-dom) for insight into how Patchwork is designed.


* [*Reactive.jl:*](http://julialang.org/Reactive.jl/) Functional Reactive Programming

  * One of the advantages of doing both server- and client-side manipulation on the server in a single language is that the same libraries, such as Reactive.jl, can be used for both.


##### Putting the Pieces Together To Create Citrus #####

The Citrus application is intended to generate Single-Page (Web) Applications (SPAs). This type of web application gives a faster, more responsive user experience and reduces network bandwidth (since non-data components are typically loaded only once), which is especially useful when the client and server are geographically separate.

Applications are coded using the Escher Web UI framework for the Julia programming language.

Citrus will be built around the Community Edition of CouchBase, although users are free to upgrade to CouchBase Enterprise Edition. This highlights one of the advantages of CouchBase over other CouchDB-compatible databases (CCDs): it comes in a FOSS edition, a Community Edition, and a commercial Enterprise Edition. None of the other CCDs have this range of licensing  options.

Database access with CouchBase will be done using N1QL, a powerful *declarative* query language not available with the CCDs. This greatly simplifies database querying and manipulation. Note that, as of June, 2016, only CouchDB has this option.

Citrus' CouchBase databases will sit behind nginx web servers. This will provide security and web access for both users and administrators.

![Citrus Tech Stack](https://github.com/CitrusTree/Citrus/blob/master/Citrus-tech-stack.png)