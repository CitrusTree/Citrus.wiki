Citrus allows components to be "watched". I.e., components can have userids associated with them so that whenever a component is changed or even (for sensitive components) accessed for reading, the user will immediately be notified of the who, where (IP address) and when the access took place and what modifications were made, if any. The latter function is already included as a useful side effect of Citrus having its own built in version control system.

Watches can be specified either by:

* explicitly selecting components to be watched

* selecting all instances of a component type

* selecting all subcomponents of a component in the project tree

A different kind of component watch can also be specified for debugging purposes. This is discussed elsewhere.