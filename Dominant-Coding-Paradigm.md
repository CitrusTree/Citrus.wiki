
From http://stackoverflow.com/questions/1784664/what-is-the-difference-between-declarative-and-imperative-programming:

"Declarative programming is when you say what you want, and imperative language is when you say how to get what you want."

Also, declarative programs don't have mutable bindings, which means that declarative programs are much easier to reason about, which in turn makes them easier to understand and modify, which in turn leads to fewer bugs."

A simple example in Python:

    # Declarative
    small_nums = [x for x in range(20) if x < 5]

    # Imperative
    small_nums = []
    for i in range(20):
        if i < 5:
            small_nums.append(i)

To tie in a C# example, generally, using LINQ results in a declarative style, because you aren't saying how to obtain what you want; you are only saying what you want. You could say the same about SQL.

One benefit of declarative programming is that it allows the compiler to make decisions that might result in better code than what you might make by hand. Running with the SQL example, if you had a query like

    SELECT score FROM games WHERE id < 100;

the SQL "compiler" can "optimize" this query because it knows that id is an indexed field -- or maybe it isn't indexed, in which case it will have to iterate over the entire data set anyway. Or maybe the SQL engine knows that this is the perfect time to utilize all 8 cores for a speedy parallel search. You, as a programmer, aren't concerned with any of those conditions, and you don't have to write your code to handle any special case in that way."