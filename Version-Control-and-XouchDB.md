XouchDB = PouchDB, CouchDB, PouchDB-server, Cloudant, and/or CouchBase

##### Conventional Version Control #####

A separate tool, not integrated with the language, is used, usually either git or subversion. Because the tool is not integrated with the language, version control can only be done at the level of text (usually detecting differences between one text line and another), rather than detecting differences between, say, functions or expressions or modules. This requires the developer to do more work when comparing versions or merging code.

##### Citrus #####

Completely integrated with the component dictionary and the project dictionaries. Differencing is based on properties and subcomponents of each component and therefore works at the level of semantics and not just at the level of text. Compare the first two code listings on the Growing a Citrus Program Node page. Note how the easy it is to see differences and merge them when looking at, say, the duplicate-ranks-removed node.
The Citrus version control is distributed. With Citrus, every developer, team, project, business unit and organization will have a separate component dictionary, each with the components appropriate to their place in the organization. This layered structure allows component scope to be right-sized in organizations. See the discussion of Security for more details.
Finally, the version control history of each node is included with that node, right in Citrus.

##### [Implementing a VCS or a Wiki using PouchDB Full Sync](https://github.com/nolanlawson/pouchdb-full-sync) #####

> "Fully replicate two PouchDB or CouchDB databases, while preserving absolutely all document history and conflicts.

> Useful for:

> * Implementing infinite undo/redo in your app

> * Building a Git-like VCS on top of CouchDB/PouchDB

> * Building a collaborative wiki, where all edits ever are preserved"

