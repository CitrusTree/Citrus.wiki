Any component can have one or more tutorial segments associated with it, each of which may be invoked by other tutorial segments in other components.

Tutorial components may also check on the values that the user enters during a tutorial.

The key is to make it easy for development teams to create tutorials for the applications they create. This can be done by mapping the tutorial onto a hierarchy and then assigning components to some of the steps.

Each node in the hierarchy will have text associated with it. The text will appear in a consistent area, say, in a text area just below the main menu, or some such.

Some nodes --especially leaf nodes -- will have components associated with them. The tutorial maker will allow components and their fields to be highlighted. There are several cases here:

* The user needs to modify a field
  * The tutorial will highlight the field in (say) yellow so that the user knows what must be filled in. Additional text may also be specified in the tutorial maker for each field, which Citrus will display in a bubble that can be moved about.
  * Note that this applies to either the component tree or the type taxonomy.

* The user needs to drag and drop a component type onto the component tree
  * The component type to be selected will be highlighted in the type taxonomy. The place where it should be dropped will be indicated by highlighting the two adjacent component tree nodes above and below the position where the node should be placed. The user will be responsible for actually moving the component into position.

* A component or component type should be deleted.
  * The component or component type to be deleted will be highlighted in red. The user will be responsible for actually deleting it.

##### Creating Tutorials #####

Tutorials are created in the development screen. Both detail tab areas (taxonomy and component) will have a "Tutorial" tab. The content will always be the same for both. This is so that the tutorial developer will always be able to work on one side of the screen while .........
