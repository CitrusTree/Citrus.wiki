##### Conventional Version Control #####

A separate tool, not integrated with the language, is used, usually either git or subversion. Because the tool is not integrated with the language, version control can only be done at the level of text (usually detecting differences between one text line and another), rather than detecting differences between, say, functions or expressions or modules. This requires the developer to do more work when comparing versions or merging code.

##### Citrus #####

Completely integrated with the component dictionary and the project dictionaries. Differencing is based on properties and subcomponents of each component and therefore works at the level of semantics and not just at the level of text. Compare the first two code listings on the Growing a Citrus Program Node page. Note how the easy it is to see differences and merge them when looking at, say, the duplicate-ranks-removed node.

The Citrus version control is distributed. With Citrus, every developer, team, project, business unit and organization will have a separate component dictionary, each with the components appropriate to their place in the organization. This layered structure allows component scope to be right-sized in organizations. See the discussion of Security for more details.

Finally, the version control history of each node is included with that node, right in Citrus.

##### Context #####

All, or almost all, version control systems track changes based on text lines in the versioned files.

##### Problem #####

Text lines often have little semantic content. In s-expression languages they have almost no content, except perhaps for comments. Using some form of semantically meaningful units is difficult, since semantic meaning varies so much from language to language.

##### Solution #####

Track changes based on semantically meaningful units. Use a pre-cursor generative format that is invariant across languages, but which can still generate code for different languages.

More: express these semantic units as components and arrange the components hierarchically. This will allow a more logical isolation of change units, since the components should be semantically cohesive, much more than text lines.

The advantage of this approach is that it tracks changes semantically, rather than merely textually.

##### Requirements #####

Track changes at the finest granularity possible, since this will communicate the most information.

Mark component changes using: direct change to this component, and change to children. This can be both or neither as well.

##### Differencing #####

When two components are compared, highlight exactly those properties and child components that are different.

When a property is selected (whether different or not) show the history info for each in a detail area.

##### Granularity #####

Only components that appear in the component taxonomy are placed under version control.
Component properties are handled when comparison is done using string comparison.

##### Implementation #####

Each component will have an associated hash value, just as files do in git.

This means that each sub-component will have its own hash value, as will the properties of an object (minus the child components). All of these hash values will then be sorted in ascending order and a hash computed on them. This makes determining where all the changes have been made quick and easy.

Once the hash values have been used to narrow the search down to one or more particular components, string and byte array comparison can be used to finish the job easily enough.

Computing hash values for a component's properties will require some sort of normalization scheme. E.g., Order all properties in UTF-8 ascending order, in JSON format, with all optional characters stripped out and exponents expressed using only "e" and "e-".

##### User Interface #####

Version history is displayed in its own tab, called "History". The current;y selected node is always the node whose versions are displayed.

The history tab has a left side (for one version's properties), a right side (for a second version's properties).
The earlier version is always displayed on the left side.

On the far left side is a list of all properties and child nodes created from the union of both versions' properties and sub-components. Node names in the list are highlighted in some manner if the values of a property are not the same.
When a property is selected, both versions of the property are displayed, along with data on who last modified it, when, and its size. Buttons on the tab make it trivial to set a version of the property in the current node to the value displayed.

This approach to version control is far more powerful and easy to understand and use than that used by git or other, centralized VC systems.