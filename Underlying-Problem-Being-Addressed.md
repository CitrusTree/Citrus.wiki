##### NodeJS #####

Web developers only want to learn one language for both client programming and server programming. The (largely unexamined) premise behind this is that the savings incurred by having to only use one language will more than offset the problems with programming in JavaScript. This is doubtful.

Here is T.J. Holowaychuk, the creator of the Express web framework and one of the NodeJS community's most prominent members, discussing a largely unknown library called "Co".

> At the time of writing Co seems to be the only one which implements robust error handling, but if you look at the Co source you’ll notice all of the try/catch blocks. If you do not use generators you effectively have to inline all of these try/catch blocks into every library you’ve ever written to make it truly robust. This is what makes writing robust code with Node.js almost impossible as it is today.  [https://medium.com/@tjholowaychuk/callbacks-vs-coroutines-174f1fe66127#.34bq1dlia]

This is a rather surprising admission that suggests that the impetus for NodeJS' rise to fame is, ahem, not entirely rational. The reason why this underlying motivation fails is two-fold:

* The payoff from using a single language is much lower than expected. This is because the libraries, development environments, testing tools, build tools, types of documentation, deployment tools, and data access methods are so different between a browser and the NodeJS server environment.

* The cost of using JavaScript on the server is much higher than is normally appreciated. Only one execution thread is available, forever. Invent callback hell to get around. Tell yourself this really is the way programming was meant to be. Forever.

##### Citrus #####

Citrus addresses two problems:

* Julia is a great programming language that is rapidly gaining adherence, yet it has a surprisingly weak web development story. (IJulia.....)

* Almost all (all?) existing web frameworks over-specify the websites they are creating.
  * On the one hand, most web frameworks are written in imperative programming languages (e.g., JavaScript, used for NodeJS, is a functional, imperative, and prototype-based language that uses lots of imperative techniques) and use the facilities of those languages. This almost always (always?) means that the imperative nature of the underlying language leaks into the web framework, infecting it with side-effects and over-specification. (This is an instance of Joel Spolsky's famous concept of leaky abstractions.)
  * If the underlying language is not an imperative language (e.g., Clojure), then the language usually has a small and relatively stable user base, usually because most developers have trouble with some aspect of the language (e.g., s-expression syntax in the case of Clojure and Common Lisp, etc.)