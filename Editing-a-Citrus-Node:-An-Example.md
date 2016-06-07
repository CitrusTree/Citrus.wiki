The following is an (incorrect) implementation of a Citrus procedure to evaluate a poker hand for the best possible straight.

![](CitrusTree/Citrus/straight01.png)

There are two problems with this code.

* In poker, an ace can be used to create a straight with either (K, Q, J, 10) or (5, 4, 3, 2). The above code only considers the first case.

* The above code assumes that the hand does not have any 3-of-a-kinds or pairs in it. If it does, the code will not compare consecutive cards properly.

Let fix those issues with the following code.


Several things are worth noting in the above code.

* Requirements can be added to a Citrus program incrementally and at varying levels of specificity.

* Modifying the code to accommodate these two significant changes was not difficult.

### Adding Documentation

Citrus comments can be written in outline mode using semi-colons. One is required, but using two is conventional, as in Julia. Comment nodes can be minimized or hidden with the touch of a button.

Note also that the contents of the ranked-cards-for-straights node were occluded before. This helped to reduce clutter in the program outline.

### Adding Test Cases

Let's add some test cases to check on ourselves. These can be added anywhere in the program and then displayed as a whole in a separate "Test cases" display screen. This shows off one of Citrus' great strengths: it separates the program specification process from the deliverable display process. Test cases can be added anywhere in the component graph, stored in the component dictionary, and then gathered together and displayed using reporting tools built into Citrus.

