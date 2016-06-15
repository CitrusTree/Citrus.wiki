##### Problem #####

Julia is vastly underutilized as a programming language, both as a systems language and as a web development language. It appears to be stuck in the number crunching ghetto. It needs a great web framework to help it break out.
Julia has only a minimal web framework at this time: JuliaWeb and Mux.

The reason for this may be related to the Jupyter project, which makes it easy to create online docs in an elegant way.
Jupyter is not suitable for creating general web sites.

Julia has several characteristics that make it ideal for a web development language:
* It's fast. Really fast.
* FP programming built in.
* This can reduce line count and bugs.
* True macro capability in a language with syntax.
* Trivially easy (no boilerplate) calls into C, Python, and Fortran, giving it instant access to a huge collection of libraries.
* Function Inlining fro even more speed and lower cost to modularizing code.
* Built in, elegant co-routines.
* Powerful numeric capabilities.
* Cach-e and growing buy-in from the scientific community that uses it now.
* Elegant syntax.
* Powerful graphics and plotting capabilities.
* Shared LLVM backends will allow cross-language optimizations

##### Needed: A Better Way to Specify Web Servers #####

Current web frameworks are still too imperative. Even when parts of a specification are not imperative, the developers must still write code in the underlying language to add functionality that could be specified purely declaratively. E.g., Django requires developers to write Python classes in order to define database tables. Express requires that javascript callback functions be written, which is also over-specification. Indeed, the callbacks are required only because the language that Express is written in -- JavaScript -- does not have an easy way to run multiple threads. This is over-specification with a vengeance, and yet tens of thousands of developers are doing this and similar things all the time.

##### The Need For Declarative Specification of Web Servers in Julia #####

Computer scientists have long known that declarative specification ("what" end state the resource should be in) of resources is vastly preferable to imperative specification ("how" the end state should be achieved) of those same resources.

There are two main problems with declarative specification: the incompleteness of some purely declarative specifications and excessive resource utilization. The first problem ultimately reduces to the latter problem.

Computer scientists have known since the 1930's that all forms of computation can be done using purely declarative specification, at least if one is willing to ignore resource utilization. When specifying a web server, the question is whether or not a declarative specification will be fast enough with acceptable memory usage.

The Julia programming language has several tricks up its sleeve that will enable it to declaratively specify web servers with high performance in ways that few other languages can match....

A New Approach To Specifying Web Servers

In Citrus, a website is defined by a component graph, which is usually a tangled tree (basically, a directed acyclic graph (DAG) which is either a tree structure or nearly one) where each node is a component and each component has a single component type stored in a data dictionary.

A developer defines a site by adding (component) type nodes from the data dictionary to the component graph, which then instantiates the properties of the new component with the default values defined by the type. At this point, the developer may modify the values of the properties or add or delete descendent components to further specify the original component. This process is repeated until the project component, which will always be the top-level component, is fully specified.

In other web frameworks, choices are written. In Citrus, choices are (mostly) selected.

Because specification is mostly about selection among a set of choices presented to the developer, CItrus predominately uses a different kind of user interface. Unlike traditional server specification, text editing is moved to the background. Instead, the user sees a component tree of all components in the project, details screens for the currently selected component, another tree view showing the taxonomy of all the component types in the data dictionary, and detail screens for the currently selected component type.

##### Summing Up #####

The Julia programming language needs a better web server development platform. A heavily declarative platform will significantly reduce programming bugs while reducing development times. This in turn means more and higher-quality web server functionality delivered to users with shorter turnaround times.

In addition, since website functionality can be easily captured and reused through the use of middleware and display templates, even greater savings can be obtained, not to mention greater standardization across different corporate departments and sites.

The Julia language is able to deliver these benefits in ways that few other programming languages can. Its combination of speed, true Lisp-style macros, highly readable syntax, extraordinary numerical programming capabilities, and solid institutional support make it uniquely suited for development of web sites in general and numerically-oriented websites in particular.

##### The Core Idea #####

Julia's combo of speed, elegant syntax, FP, and macro capability make it unique.

Macros and function inlining plus native speed mean that Julia can generate exceptionally fast code from a declarative model of a system. This lowers developer resistance to using it.

##### See Also #####

[The Data Dictionary](data-dict)

[The Presentation Model](Presentation-Model)

[About the Name](https://github.com/CitrusTree/Citrus/wiki/About-the-Name)