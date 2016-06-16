There are several of these that are combined into one uber tool.

* Data dictionary specification tool
* Security model specification
* Presentation model specification
* Deployment model (feed into Ansible, since Julia can call into Python???)

Core principles:
* DRY code at all times
* Don't reinvent. Steal from the best with pride.
* Declarative programming uber alles!
* Use separate models (data dictionary, presentation, configuration management, security) to generate code.
* Generate Julia code using macros and inlining.