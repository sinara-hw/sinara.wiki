# The Wiki

The Wiki is the a main source of documentation for the Sinara ecosystem, explaining what the hardware can do and how it was designed to be used. It is mainly maintained by the community, and needs help keeping it up to date.

## Board-level pages

There is a page for each EEM/AMC+RTM. These pages should begin with an overview, containing:
- Brief description of what the board does and how it is intended to be used
- Photograph 
- Link to detailed PDF documentation
- Link to schematic and other files on GitHub
- Link to any relevant Artiq pages (e.g. drivers)

This overview should be followed by a bullet-pointed specification, including things like:
- Current hardware version/status
- Suppliers and rough cost
- Power consumption
- Required minimum air flow (only for higher power EEMs)
- Size
- Number of EEM connectors

Finally, post links to relevant issues, measurement data/figures, advice, etc.

# GitHub releases and file management

## Release versioning

* **v1.0rc1**: first design/schematics review before the first prototype
* **v1.0rc2**, **v1.0rc3**, ...: subsequent design/schematics reviews
* **v1.0**: first prototype
* **v1.1**: first "production" run with minor tweaks
* **v2.0**: second (sometimes major) iteration of the design, potentially denoting only a prototype run.
* **v2.1**, **v2.2** etc would be production runs including minor tweaks.

The git commit corresponding to each release should be tagged with a name like *Kasli/v1.0rc1*, allowing the source files for that release to be easily located.

## File management

The repository is for "source files" only, so please don't add "output files", such as schematic PDFs, gerbers, drill, XY, BOM, renderings, .cce files, etc. into the repository. These files should only be uploaded as part of a release and are uploaded to the [releases](https://github.com/m-labs/sinara/releases) that are generated from the [tags](https://github.com/m-labs/sinara/tags). Design reviews etc are treated as "release candidate"/rc releases using the same system.