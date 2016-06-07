The term data dictionary could mean either a dict of component types or a dict of components. We use it here to refer to all the data types, whether defined by the system or the user, that are used by a Citrus instance.

To jump start our intuition, we will view all DD entries are definitions of Lisp forms. This analogy will guide our thinking.

Each component will have an immutable uuid as a key.

Data dictionary entries may need any of the following:
* uuid
* version (positive integer incremented in change)
* name
* fingerprint (SHA-2)
* parent type (only one to simplify things)
* datatype
* pure?
* brief description
* main description
* parameters
  * parameter
    * name
    * required?
    * allowed-types
* constraints
  * [ constraint ]
  * parameter position/key
  * results
    * result
      * allowed-types
* code-generators
  * code-generator
    * code-gen-type
    * code-gen-spec
* testing
  * build up
  * test cases
    * test case n
      * input-arguments
      * expected-result
  * tear down
* examples

Most items can be defined in several languages. DRY principles apply here.

* Query parameter name
* Description (multiple languages perhaps)
* Domain context and meaning
* Tooltip (multiple languages)
* Caption (multiple languages)
* Data definition
* General data type, width, decimal places, leading zeros, range of values, value set, etc.
* Default Julia implementation type
* Formatting (more than one allowed, but with a default format specified)
* ????? Defining DD entries as pure functions / expressions means that they can be invoked in many more contexts than impure functions, since pure functions don't modify there environment and any values that the function references are reads of constant values.  ?????
* Database table/view and column(s) or functions or expressions, etc., if a relational DB.
* Access paths and expressions for MongoDB and CouchDB.
* Validation definition
* Security constraints and access control
* Input masks
* Foreign key constraints
* Versioning history
* Default value
