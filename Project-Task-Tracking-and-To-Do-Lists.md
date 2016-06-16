##### JavaScript and Other Conventional Languages #####

In conventional languages such as JavaScript, project task tracking is done in a completely separate product such as Microsoft Project or an Excel spreadsheet. This approach separates the tracker from what is tracked and can lead to stale data.

##### Citrus #####

In Citrus, project task information is added directly to the node that most closely captures the scope of the task. Consider the following task and note how tightly what is to be done is tied to where it should be done and by whom.

![Winning Hands](https://github.com/CitrusTree/Citrus/blob/master/winning-hands.png)

Unlike conventional source code files, which tend to visually flatten all hierarchies, Citrus nodes can naturally scope tasks to the correct level of functionality. Moreover, since the task data is stored in a database that is, by definition, always current, it's straightforward to compute who is scheduled to do what and when it is due. Citrus' reporting tool can be used to create ad hoc reports about project information.