## Goals of This Roadmap

* Describe the needs that Citrus must address
* Lay out a vision to address those needs
* Lay out a high-level strategy to achieve it
* List the principles that will guide the implementation of that strategy
* List the modules that will be needed to implement the strategy according to the principles
* Define high-level requirements on those modules
* Define the requirements for a Minimum Viable Product
* Sketch an implementation sequence for the MVP


## Vision
* A web application written in Julia initially, then later in itself (Citrus).

## Core Principles
* Commit to a single database.
* Eat our own dogfood.
  * Citrus will be written in itself as soon as it's reasonably viable.
  * A full user interface isn't necessary initially.
  * Citrus data must be stored in the application as Julia constructs that can be translated to and from BSON


## What Needs to be Done?



### Database
* The choice of database can impact 