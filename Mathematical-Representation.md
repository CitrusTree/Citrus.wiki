##### MathJAX (for JavaScript) #####

MathJAX is "a JavaScript display engine for mathematics that works in all browsers". MathJAX supports several notations.

The following is an example of generating mathematical symbols using [AsciiMath](http://asciimath.org/).

![MathJAX](https://github.com/CitrusTree/Citrus/blob/master/MathJax.png)

##### Citrus #####

In Citrus, the above would be rendered using the following component structure.

* equals
  * summation
    * lower_limit(1)
    * upper_limit(n)
    * exponent
      * dummy_variable(i)
      * power(3)
  * squared
    * division
      * dividend
        * multiply
          * n
          * increment(n)
      * divisor(2)