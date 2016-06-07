The following is an (incorrect) implementation of a Citrus procedure to evaluate a poker hand for the best possible straight.


There are two problems with this code.

* In poker, an ace can be used to create a straight with either (K, Q, J, 10) or (5, 4, 3, 2). The above code only considers the first case.

* The above code assumes that the hand does not have any 3-of-a-kinds or pairs in it. If it does, the code will not compare consecutive cards properly.

Let fix those issues with the following code.


