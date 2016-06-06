## NodeJS / Express vs. Citrus

### Base Languages
* JavaScript
* Julia

### Underlying Problem Being Addressed
* Web developers only want to learn one language for both client programming and server programming.
* Julia does not yet have a well developed web framework.
  * Existing web frameworks for other languages are too imperative

### Dominant Coding Paradigm
* Imperative
* Declarative

### Syntactic Elegance
* Poor. JS was literally designed in 10 days. A derivative language called CoffeeScript is sometimes used to try and clean up JavaScript's syntactic and semantic mess.
* Excellent. Julia's syntax is beautiful and rich enough to signal intent to developers, yet simple enough to enable true Scheme-style macros to be written. This is an unusual combination that is very powerful.

### Package Manager
* [NPM](https://www.npmjs.com/)
* Pkg (fully integrated into the Julia language)

### Number of Publically Available Web-Related Packages
* 128,000 + (https://www.npmjs.com/search?q=http)
* A few dozen (https://github.com/JuliaWeb)

### Mathematical Representation
* [MathJAX](https://www.mathjax.org/). Complex to write.
* Simply create a hierarchy of the correct mathematical components in Citrus and the correct symbolism will be laid out.

### Client-side Development
* In JavaScript, but with a completely different set of libraries and tools. Reactive-based development requires additional libraries.
* Can also be written in Julia using the Escher package, which has a comprehensive set of widgets built in. Fully reactive based development.

### Client-Server Interaction
* Conventional approaches are typically used here, including page-based request-response processing and AJAX.
* Handled automatically by Escher client-side framework, which allows web browser interfaces to be written entirely in Julia instead of JavaScript.

### Version Control
* External tools, typically git or subversion. None of the tools interprets source text at a semantic level, which makes semantic operations like differencing less useful.
* Completely integrated with the component dictionary and the project dictionaries. Differencing is based on properties and subcomponents of each component and therefore works at the level of semantics and not just at the level of text.

### Configuration Management
* Not integrated with NodeJS, NPM, or Express. Developers and system administrators use external tools that typically have no integration with development environments.
* Fully integrated with Ansible through a comprehensive collection of Ansible components stored in the component dictionary. This makes web site deployment and upgrades straightforward, since all site component information is directly available to Ansible due to its integration with Citrus. See this page for an example of how this will appear to the user: [Main Screen](CitrusPalm.png).

### Editing Environment
* Varies. Programmers' editors such as Atom, vim, emacs, and Sublime Text or IDE's such as IntelliJ and NetBeans.
* All editing is done in a web application that is centrally controlled by the parent organization, by a SAAS site, or locally on a developer's machine. Having a centrally controlled website reduces security risks and improves configuration management.

### Automatically Constraining the Component Search Space
* This functionality is often made available in text editors and IDEs. However, the constraints proposed by the tools are often too narrow.
* Citrus will search both the component dictionary and the project dictionary to create a list of all acceptable components. Searches can include any level of component space search.

### Security
* None built in. It's up to each developer on a team to get the security settings correct and to use component versions that do not have security flaws.
* Integrated directly into the component dictionary, which is curated at both the global level by the Citrus team, at organizational levels for those groups that wish it, and at the developer level for working copies in development.

### Institutional Support
* [Very strong](https://nodejs.org/en/foundation/). Overseen by the NodeJS Foundation, which includes Microsoft, IBM, Google, RedHat, Intel, Fidelity Investments, etc.
* Weaker. M.I.T. is ground zero for development efforts and the core language members are based there. This at least gives the language some institutional caché. Julia is a young language and usage is rapidly growing, but still lags far behind JavaScript. Public buy-in from some major institutions would give the language a big boost.

### Project Tracking
* Separate tools only. No integration at all.
* Attached as a list directly to components, which minimizes source code cluttering. User name and timestamp tracking is automatic. Can be attached to project level tasks as subtasks for greater management visibility.
  * All task information about a component type can be accessed by running reports against all instances of that type. This helps managers in assigning tasks and in estimating time required.

### Requirements and User Stories
* No framework support. External tools must be used.
* Attached directly to component. Makes use of the different levels of the Citrus project component hierarchy to locate requirements at the appropriate level.

### Program Storage
* Stored in collections of text files scattered across multiple directories.
* Stored in multiple levels of version control dictionary databases along with all components and project data. This boosts security and code integrity and allows management to control exactly which components and versions are allowed into their applications and in which business units.

### Project Reporting
* Separate tools are used.
* Tightly integrated with the code, tests, documentation, etc.

### Documentation and Literate Programming
* JavaScript has automated API generation tools and Markdown processors, but these are modest advances.
* Built right into Citrus' component framework.
  * All documentation of components is done once in the component dictionary for generic properties and then again, at the instantiated component level, in the project dictionary for more specific information.
  * Citrus has an advantage over conventional approaches of storing its documentation right next to the source code.

### Automated IJulia Notebook Generation
* No support for automated generation.
* IJulia notebooks, with documentation and tests, can be automatically generated from Citrus components.

### Checklists
* Not used to any significant extent.
* Built into the component types. Checklists have long been a staple of pilots and have recently become more common in surgeries, after studies showed that patients received better treatment outcomes when they were used. When a developer completes a component, he or she can then check items off of the checklist to make sure that nothing important was missed.

### Input Validation
* Program specification is based on the conventional approach of free form text entry into text editors.
  * This requires developers to do an excessive amount of searching in what often should be, but usually isn't, a sharply constrained search space to find an appropriate program object.
  * It also requires an excessive number of decisions to be made, down to the level of which characters to enter. In short, too much overspecification.
* In Citrus, the developer is presented, as much as possible, with selections rather than free form text fields (though the latter are often required).

### Pre-conditions and Post-conditions
* Requires a separate library. Assertions must be mixed in with the source code. While assertions convey useful information about the source code, they may in some situations obscure the developers intent due to cluttering.
* Function components (which is most components) allow pre- and post-conditions to be specified on all parameters and selectively turned on and off. Also, input validation constraints (which operate at component specification time) can also be repurposed as runtime assertions.

### Error Tracking
* Rarely even done.
* All PRE and POST condition failures are automatically recorded in the component type and stored in the component type dictionary. The number of modifications to the component can be stored as well.
  * These can later be extracted for statistical analysis, along with information about the number of SLOCs in the component, etc.

### Testing
* A wide variety of tools. With all of these, developers will almost always write the tests in a separate file from the source code they are testing. This can easily lead to stale tests.
* All components that instantiate as functions have a testing component type automatically created for them.
  * This type defines fields and conditions for all of a function's inputs and outputs. These may be inherited from the parent component's definition. 
  * These components simplify the entry of test data. They can optionally check input and output values against previously defined constraints.
  * Build-up and tear-down code can also be added to the test components.
    * Citrus has an advantage here as well, since it can automatically determine which variables will need to be included in the build-ups and tear-downs.
    * Also, test values in the components can be quickly referenced by selection, rather than having to be re-entered.

### Build Process
* A variety of tools, most of which are in a specific build language, typically an Embedded Domain Specific Language.
* Defined by components retrieved from the component dictionary, which are then further specified by editing their fields. The main advantage over existing scripting languages is that developers don't have to remember the details of a new language that they only use occasionally.

### Shell Scripting
* bash, zsh, csh, Powershell, MSDOS scripts.
* Shell scripts are components that are stored in the component dictionary along with other components. Running a shell command or script just becomes a matter of instantiating the script by filling in its parameters and then executing the shell command or script. Inputs can be validated, just as they are for other programs and functions.

### Database Migrations
* node-db-migrate package (https://github.com/db-migrate/node-db-migrate), https://db-migrate.readthedocs.io/en/latest/Getting%20Started/the%20commands/) and others.
  * db-migrate makes use of text scripting. It does not have an easy to use GUI interface that allows scripts to be generated.
  * Database components, such as tables, field types, foreign key constraints, indexes, etc. are stored in the component dictionary.
    * Since these are already available, and since Citrus incorporates its own component-based version control system and configuration management system, database migrations are relatively straightforward matter.

### Definition of Database Test Data
* Various conventional approaches
* Like some existing web frameworks, Citrus can load database schemas and then automatically generate a complete website that allows entry of data into the database, including selection lists populated from foreign key relations.
  * However, unlike most existing frameworks, Citrus can do input validation. This allows full integration of program test data with database test data.
