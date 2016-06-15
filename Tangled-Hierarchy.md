A tangled hierarchy is a directed acyclic graph (DAG) that is isomorphic to a hierarchy, or "nearly" so. I.e., the minimum percentage of nodes that would need to be removed from the DAG to create a true hierarchy is small (say, less than 10%).

Tangled hierarchies are common in software development. Developers prefer to model software systems as hierarchies, since these have a number of useful properties that DAGs in general do not have. Software systems must take efficiency considerations into account, however, and this often prevents these systems from being modeled as true hierarchies. However, if the systems cannot be modeled as pure hierarchies, they can usually be modeled as near hierarchies, with the differences attributed to efficiency concerns. This accounts for their prevalence in software systems.

##### References #####

http://ericsink.com/vcbe/html/directed_acyclic_graphs.html

https://en.wikipedia.org/wiki/Directed_acyclic_graph
