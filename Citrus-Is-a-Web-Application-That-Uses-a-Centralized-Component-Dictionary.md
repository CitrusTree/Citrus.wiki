Citrus' centralized data dictionary is the key to standardizing presentation and functionality across the enterprise. There are several reasons for this:

* Citrus is a web application. 
* Citrus component dictionaries can exist at multiple levels. See the Security page for more.
* All of its functionality can be controlled, for all users, from a single site. This site can in turn pass component requests up to higher-level dictionaries.

Citrus' data dictionaries will have access control. The only components that a developer can view, use, modify, or delete are those components that are both visible and enabled for usage by that developer. See the discussion of Security for more details.

As a simple example, assume that we want all subsidiaries of Acme, Inc. to use the same themes and components for all of Acme, except that different subsidiaries need different headers and footers and a few other components. With multiple levels of component dictionaries and a tangled hierarchical structure within each dictionary, it becomes easy for an organization to localize components to the right scope.