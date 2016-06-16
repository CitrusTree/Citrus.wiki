Since all aspects of a Citrus project are stored in a single project database, and since that includes data on past usages of component types, there is a rich and tightly integrated set of data to draw on for generating reports.

Also, the Citrus project database is a [tangled hierarchy](https://github.com/CitrusTree/Citrus/wiki/Tangled-Hierarchy). This works well for reporting, which is often hierarchical or nearly so.

The exact reporting tools that will be available for Citrus depend on the choice of database. The Citrus project will use the CouchBase database on the server and PouchDB on the client (browser) for Citrus component dictionaries. CouchBase implements the N1QL database language, which will serve as the basis for report generation.