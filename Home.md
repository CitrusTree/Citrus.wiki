### Problem


![test](Citrus/Screen Shot 2016-06-13 at 5.15.48 PM.png)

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

### The Core Idea

Julia's combo of speed, elegant syntax, FP, and macro capability make it unique.

Macros and function inlining plus native speed mean that Julia can generate exceptionally fast code from a declarative model of a system. This lowers developer resistance to using it.

### See Also

[The Data Dictionary](data-dict)

[The Presentation Model](Presentation-Model)

[About the Name](https://github.com/CitrusTree/Citrus/wiki/About-the-Name)