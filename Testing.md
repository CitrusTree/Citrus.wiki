##### JavaScript #####

JavaScript has a wide variety of testing tools. With all of these, developers will typically write tests in files that are separate from the source code they are testing. This can easily lead to stale tests.

Also, JavaScript (like almost all popular languages used today) is not naturally functional. This means that developers typically don't feel a need to write pure functions (i.e., functions that don't modify variables outside of the function). This makes testing more complex.

##### Citrus #####

Citrus generates Julia code, which is more functionally oriented than JavaScript. This means simplified testing of functions, relative to JavaScript. For more on how Citrus handles testing, see the Adding Test Cases section in Growing a Citrus Program Node.