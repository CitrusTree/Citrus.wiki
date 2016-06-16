##### How Web Servers Work (Very Short) #####

Citrus is a web server generator. It's impossible to understand how Citrus works and what makes it different without understanding how a typical web server works.

A web server takes is sent a "request" by a user, typically by the browser that the user is using. The request data comes in the form of data in a request object. The web server then parses the request data, does calculations or other processing, possibly accessing a database, and then creates a response object, which is sent back to the browser.

In order to do its job, a web server must perform computation on the request data and build up the response object. Many of the kinds of computation that need to be done are specific to web servers and recur over and over. These standard computation patterns can be isolated in packages called middleware.

Packaging Functionality Into Middleware

Among the most important components needed to specify a website are middleware components. Middlewares (the term can be used as both a mass noun and a count noun) are so-called because they reside "in the middle" between a request object and a corresponding response object. I.e., between the input from the user and the output to the user.

For instance, Express is a popular web framework that makes heavy use of middleware. Express 4.x is relatively declarative thanks to making heavy use of middleware, so we will use that framework as an example.

The Express site lists the following as [key middleware components](http://expressjs.com/en/resources/middleware.html), which gives some idea of what middleware do:

* body-parser: previously express.bodyParser, json, and urlencoded. See also:
* body
* co-body
* raw-body
* compression
* connect-image-optimus: Connect/Express middleware modules for optimal image serving. Switches images to .webp or .jxr, if possible.
* connect-timeout
* cookie-parser
* cookie-session
* csurf
* errorhandler
* express-debug: unobtrusive development tool that adds a tab with information about template variables (locals), current session, useful request data, and more to your application.
* express-partial-response: Express middleware module for filtering-out parts of JSON responses based on the fields query-string; by using Google API’s Partial Response.
* express-session
* express-simple-cdn: Express middleware module for using a CDN for static assets, with multiple host support (For example: cdn1.host.com, cdn2.host.com).
* express-slash: Express middleware module for people who are strict about trailing slashes.
* express-stormpath: Express middleware module for user storage, authentication, authorization, SSO, and data security.
* express-uncapitalize: middleware module for redirecting HTTP requests containing uppercase to a canonical lowercase form.
* helmet: module to help secure your apps by setting various HTTP headers.
* join-io: module for joining files on the fly to reduce the requests count.
* method-override
* morgan: a logger
* passport: Express middleware module for authentication.
* response-time
* serve-favicon
* serve-index
* serve-static: module for serving static content.
* static-expiry: fingerprinted URLs or Caching Headers for static assets including support for one or more external domains.
* vhost
* view-helpers: Express middleware module that provides common helper methods to the views.
* sriracha-admin: Express middleware module that dynamically generates an admin site for Mongoose
* express.limit
* raw-body
* express.multipart
* connect-busboy
* multer
* connect-multiparty
* express.query
* qs
* express.staticCache
* st
* connect-static

The key points here are:

Most of the functionality done by web servers can be isolated and packaged into a few dozen middleware components. Most of the remaining functionality can be packaged into a few hundred additional components.

These components are placed in pipelines, with the request at one end and (typically) the response at the other end.
Which requests go to which pipeline is determined by comparing the URL sent by the user with routes that are attached to each pipeline. When there is a match, that pipeline is used to process the user's request.

The vast majority of these middleware components can be specified purely declaratively by specifying just a few options. Writing imperative code is seldom required.

These middleware components can be usefully classified into a taxonomy of components, which will make it easy for developers to search for the required component when the project component graph is being specified.

##### References #####

[Express Third-Party Middleware](http://expressjs.com/en/resources/middleware.html)
