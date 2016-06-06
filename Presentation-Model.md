Since the site will be declarative, it should be possible for developers to specify almost all of the site using only drag-and-drop components displaying forms, followed by the users filling in the form fields.

Citrus will use the [Escher web UI framework](http://escher-jl.org/) or a more conventional approach such as [Bootstrap](http://getbootstrap.com/), depending on whether Escher proves to be a viable option.

The following is not fixed.

Using Bootstrap 4 should eliminate some of the need for JS for standard web sites.

This tool will simply generate a Julia dictionary containing the entire specification for the website.

Bootstrap 4 will be used (and required, I think) to handle presentation styling. Fixing this in advance cuts down on decision making and guarantees that the CSS/JS framework will be stable and dependable for a long time to come.

Note that pure FP (i.e., code written using only pure expressions) is itself purely declarative. Drag and drop and FITF can be used here as well. This means encouraging the use of FP in order to make that part of the site declarative as well. Julia has great FP capabilities.

Having this capability in an extremely fast website would be revolutionary, though developers might not like the fact that website creation would be so simple.

The DD must be able to talk to the databases in order to update itself and check for consistency.
Also, it's the natural place to handle DB change management, upgrades, and reversions.

In addition, the site itself will be defined by a presentation model.

### The website

* Almost all components can be defined declaratively.
* Drag and drop from component trees, the DD, the PM, and FP functions.
* Have "escape clause" components that allow declarative programming.
* A hierarchy of all pages
* Page components are stored as templates.
* Static web pages are stored as templates as well, just templates that don't need values to instantiate.
* Templates are HTML element hierarchies, plus expressions, if necessary.
* The presentation model is fundamentally a set of templates and template components.
* Uses the Data dictionary, which is separate.
* Routes for each page
* When a template has routes, it becomes a page. Certain templates (e.g., 404's) are also pages, but don't have routes.
* Query parameters are defined in the DD and merely referenced in the PM
* Static web pages (use Hiccup, also declarative)
* Web page templates (also declarative, except for JS beyond what Bootstrap supplies)
* DB tables and columns (declarative)
* SQL statements, if needed (declarative)
* Use DnD and FITF for these. 
* Macros and function inlining are used to generate low-overhead code