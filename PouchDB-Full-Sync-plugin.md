Many applications created with Citrus, and the Citrus codebase itself, will require that all data revisions be retained until explicitly archived. By default, XouchDB retains only the leaf nodes during replication. The PouchDB Full Sync plugin overrides this behavior and replicates all interior nodes in addition to all leaf nodes.

It can also be used to implement a VCS or a Wiki.

##### [Implementing a VCS or a Wiki using PouchDB Full Sync](https://github.com/nolanlawson/pouchdb-full-sync) #####

> "Fully replicate two PouchDB or CouchDB databases, while preserving absolutely all document history and conflicts.

> Useful for:

> * Implementing infinite undo/redo in your app

> * Building a Git-like VCS on top of CouchDB/PouchDB

> * Building a collaborative wiki, where all edits ever are preserved"

