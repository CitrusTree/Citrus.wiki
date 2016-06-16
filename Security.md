Integrated directly into the component dictionary, which is curated at both the global level by the Citrus team, at organizational levels for those groups that wish it, and at the developer level for working copies in development.

Organizations and open-source projects can include whichever version they want to allow their developers to have access to. This access may be any combination of read, download, and upload.

Note that it is sometimes useful to allow developers to download code without being able to see it. For example, organizations may wish to hide production database passwords from developers, yet the production databases may still need to be debugged. If all debugging is done through Citrus' debugging interface, then only selected developers can be given create, read, write, or delete access to particular nodes and (optionally) their sub-nodes. This enhances database security.

In addition, management may wish to limit access to only curated versions of selected components, excluding all others from download or even from being read. Blocking read access is one way to prevent developers from circumventing download restrictions by rewriting components in a local component database.

Citrus component databases can be layered, one on "top" of another, which each layer providing an additional layer of filtering between itself and the global Citrus component database.

Since all component access in Citrus must pass through local component database(s) and their filters, organizations can block access at the enterprise, subsidiary, business unit, department, project, or team levels. This helps to reduce "cowboy coding" and reduces risks of malware leaking into applications.

Citrus components also include fields for storing fingerprints. An MD5 or SHA1 fingerprint for a code library can be stored in the component dictionary, with or without the actual library itself. Citrus will automatically check the fingerprints of any components that it downloads. Components can be stored locally, made available for download from the next level up (which may in turn pass a download request up to its next level), or blocked from access using the previously mentioned access constraints.