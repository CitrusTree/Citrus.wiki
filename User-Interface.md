The user interface is based around four tab controls, two on the left side of the screen for the component taxonomies (one for the master component type listing in a tree view and one for the detail forms describing the component type selected in the TV) and two tab controls on the left side of the screen (the same as for the component types, except the TV is structured around the composition relationships).

The far left side of the page is a tab control that contains a set of tree views, one TV per model type. Each of these TVs is a dictionary of components for their model type. These components can be supplied by PalmTree or defined by the user.
Immediately to the right of that there is another tab control that contains one TV per model type. Each of these contains the specifications for all components in that model, arranged in a tangled hierarchy.

To specify a complete system, the user specifies all components of each required model and then initiates generation of deliverables (source code, documentation, DB migrations, configuration management scripts, etc.)

To specify a model, the user typically does the following until all models are complete:

* Select a component from the component type (CT) taxonomy tree view (CTTV) on the far left.

* Examine the detail screens (to the left of the CTT) for the selected component to see if this is the correct component.
Optionally, modify the values or fields in the CT.

* Drag and drop the (possibly modified) component type onto a node in the component model TV (CMTV) next to it.

* The component type is instantiated in the component model with the defaults and any values that can be calculated.

* Component fields and descriptions are displayed in tabs to the right of the CMTV in the model's detail tab control (CMDTC). The number and type of tabs varies with the component type.

* The developer fills in the fields of the component instance using the forms in the CMDTC.

* A set of master tree views displayed in a tab control near the left side of the screen.
Each model type in the system has one tab in the CTTV  tab control and one tab in the CMTV tab control.

##### Example #####

Consider the Ansible module component called mysql_db, which adds or removes databases from a remote host.

Imagine that the CTTV has a section that looks like this:

* Databases
  * MySQL
    * mysql_db
    * mysql_replication
    * mysql_user
    * mysql_variables
  * PostgreSQL
  * Oracle
  * DB2
  * MS SQL Server
  * MongoDB

The user selects "mysql_db" in the CTTV, since s/he wants to add a MySQL DB to a remote host. When the mysql_db item is selected in the CTTV, a list of property components appears, as seen below.

![](https://github.com/CitrusTree/Citrus/blob/master/UI-part1.png)
![](https://github.com/CitrusTree/Citrus/blob/master/UI-part2.png)
