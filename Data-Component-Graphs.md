There is a single root node called "procedure".

The tree is constructed ("decorated") such that each node in the tree is a component or property of its parent node.

An item can only be placed in the tree such that it can be computed based on values already computed in the post-order traversal ordering.

Only values that were previously computed in a post-order traversal of the tree are allowed to be used to compute a value.

When assigning a property P to a node N (i.e., making P a child of N), it should be attached to the lowest level node that will allow it to be computed.

The input and output sections should do as little processing of their components as possible.

The key to creating D3T programs is to start by simply describing the data relationships, with the proviso that the compute ordering rule must not be violated.

There's a difference between a node being set and a node being complete.

The problem solved. The word string, the word length, and (say) the number of special characters in the word should all be considered children of the same node, with the word string as the first child node so that the others after it can be computed from it. This feels a bit artificial but if it generates the right result, that's what we want.
A node is considered complete if and only if all of its child nodes have been computed and its expression has been evaluated.

It may not make that much difference, at least initially, how nodes are placed as long as they are in the right traversal order. A better placement can always be done later.

Consider the following:
▾	a-card
•	card-string
•	card-suit
•	card-rank-char
•	card-rank-num
•	is-ace

"a-card" is set and complete at the same time, so that distinction no longer matters. The difference is that card-string has to be set before the other fields.

A constant node, whether literal or named, is always computed and complete. This means that all constant nodes can be placed at the very beginning of the D3T, but it is better to allocate them in a property-based fashion, just as for non-constant nodes.

The main idea behind D3T is to reduce something that can be rather complex -- writing a program -- to something simpler -- defining the property relationships for all of the data that a program will need to compute. The latter isn't everything, but it is a huge start.

Once the data composition graph (DCG) has been defined, many of the nodes will need to have an expression assigned to them.
