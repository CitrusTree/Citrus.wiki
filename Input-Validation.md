Input validation can take a number of forms:

* Constrained choice: The user can only enter allowed values:

  * slider

  * checkbox

  * radio button group

  * listbox (dropdown or standard)

  * treeview (as a generalized listbox)

* Set: All valid values specified as a set

* Range: Specified by minimum and maximum values

* Predicate: A lambda expression whose value is treated as truthy or falsy

For instance, a middleware component that normalizes the text of a request header parameter needs to know which parameter to normalize. Instead of forcing the developer to remember the exact spelling and casing of the header key, the developer will simply be presented will a multi-selection listbox that allows him or her to select, rather than type, all of the parameters that need to be normalize.