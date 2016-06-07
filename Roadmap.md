## Goals of This Roadmap

* Describe the needs that Citrus must address
* Lay out a vision to address those needs
* Lay out a high-level strategy to achieve it
* List the principles that will guide the implementation of that strategy
* List the modules that will be needed to implement the strategy according to the principles
* Define high-level requirements on those modules
* Define the requirements for a Minimum Viable Product
* Sketch an implementation sequence for the MVP

## Need To Be Addressed

There is a need for a way to efficiently create fast, secure, database-backed websites, written in the Julia programming language, that automates support of organizational standards across multiple layers of the organization.

## Vision
* A web application written in Julia initially, then later in itself (Citrus)

## Core Principles

* Commit to JSON/BSON as the sole storage format

* Eat our own dogfood

  * The fastest way for Citrus developers to learn Citrus and what it needs is for them to use it to develop something

  * Citrus will be rewritten in itself as soon as it's reasonably viable to do so

* Create a Minimum Viable Product in Julia

  * A full user interface isn't necessary initially.

    * Some parts of the MVP can be written using Julia literals, especially when the parts are only written once

  * MongoDB 3.2+ with the Wired Tiger DB engine will be the only database usable with the MVP

* MVP Modules

  * Database (MongoDB 3.2)

  * Database-application interface module

  * The main Citrus screen, but with only the main (property) tabs

    * Do not implement a menu at this time, except as necessary to load and save a project dictionary

      * For the MVP, hard-code the loading and saving of the Citrus project component dictionary

  * Web editor for any component

* Initial component set

  * If Escher works as needed, then wrap just those Escher components that will be used in the MVP and no others

    * If not, use the latest Bootstrap 3.x components

  * Wrap any components that were used to create the initial application in Julia and that were specified more than once

  * Add a "Julia literal" component that will allow 

* Create an Initial Version In Citrus Using the MVP

  * Same as the MVP, but written in Citrus

  * Wrap all component-like objects as Citrus components

  * The initial Citrus version must be able to access two or more component databases
   
* Component List: Both Versions

  * User Interface

    * Text area
    * Property List
    * Tab control
    * Tab
    * Vertical Separator
    * Vertical Scrollbar
    * Treeview (not currently in Escher or Bootstrap)
    * List Box
    * 




