##### NodeJS #####

Worse than conventional. Because JavaScript runs in a single thread in the browser, NodeJS does as well. This makes it necessary for developers to constantly create event handler routines ("callbacks") to deal with events that occur outside of the (single) program thread. This is, quite simply, a mess. Promises promise (sorry!) to reduce the load here, but even promises are fundamentally a hack required by JavaScript's single threaded execution model. The result is that it is not uncommon for callbacks to be nested four and five levels deep. This is easily NodeJS' biggest weakness.

##### Citrus #####

Citrus takes the view that every data structure in a program with a stream interface should have its own lightweight thread (Julia calls these "Tasks" or "Coroutines").

Solving this problem eliminates one of the biggest problems with Functional Programming: how to deal with data transformation between mismatched data structures.

Citrus removes the complexity that would normally be incurred with this approach...

##### Simplifying Complex Flow of Control #####

* JavaScript

  * Worse than conventional. Because JavaScript runs in a single thread, NodeJS does as well. This makes it necessary for developers to constantly create event handler routines ("callbacks") to deal with events that occur outside of the (single) program thread. This is, quite simply, a mess. Promises promise (sorry!) to reduce the load here, but even promises are fundamentally a hack required by JavaScript's single threaded execution model. The result is that it is not uncommon for callbacks to be nested four and five levels deep. This is easily NodeJS' biggest weakness. | Citrus takes the view that every data structure in a program with a stream interface should have its own lightweight thread (Julia calls these "Tasks").

* Citrus

  * Citrus takes the view that every data structure in a program with a stream interface should have its own lightweight thread (Julia calls these "Tasks").

  * By default, Citrus runs each input and output stream, as well as the model layer, in a separate lightweight thread. This allows flow of program control to be dramatically simplified. Citrus also allows the model layer to run as many threads as needed to simplify program flow.

  * Solving this problem eliminates one of the biggest problems with Functional Programming: how to deal with data transformation between mismatched data structures.

  * Citrus removes the complexity that would normally be incurred with this approach.