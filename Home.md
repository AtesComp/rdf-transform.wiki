# The RDF Transform Wiki!
### _Where you can find "the juice!"_

RDF Transform is a RDF data transformer with advanced features such as an exportable template to use with other projects, extensive RDF Export formats, universal controls across all nodes and properties, and enhanced export buffering.

Resizable dialogs with scrolling panels are a nice feature too!

This project uses a graphical user interface (GUI) for transforming OpenRefine project data to RDF-based formats. The transform maps the data with a template graph designed using the GUI. The template can "batch" process projects using its API (see the Batch processing wiki page).

RDF Transform is based on the venerable "RDF Extension" (grefine-rdf-extension). However, it has been thoroughly rewritten to incorporate the newer Java and JavaScript technologies, techniques, and processing enhancements.

**NOTE**: The latest releases (2.3.0 and above) only works with OpenRefine 3.9 or better due to Expanded CSRF protections.

**NOTE**: The releases 2.2.2 and above only works with OpenRefine 3.6 or better due to upgraded Apache Jena library features that are not backward compatible. The features are related to the RIOT RDFFormat values used to export RDF data.  All used RDFFormat values must be present during initialization of the Exporters. Otherwise, the RDF Transform initialization will fail and the server-side system will not properly start. Checks are processed in an attempt to report success or failure.

## Documentation and Tutorial
Once installed, the RDF Transform extension contains an internal website containing related documentation and a tutorial. Use its "See the docs." link in the RDF Transform dialog.

# Releases
<!-- RDF Transform Version Control -->
The release catalog lists the latest and previous releases.

## Latest Release
[v2.3.7](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.7)

## Previous Releases
[v2.3.6](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.6)<br />
[v2.3.5](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.5)<br />
[v2.3.4](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.4)<br />
[v2.3.3](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.3)<br />
[v2.3.2](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.2)<br />
[v2.3.1](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.1)<br />
[v2.3.0](https://github.com/AtesComp/rdf-transform/releases/tag/v2.3.0)<br />
[v2.2.4](https://github.com/AtesComp/rdf-transform/releases/tag/v2.2.4)<br />
[v2.2.3](https://github.com/AtesComp/rdf-transform/releases/tag/v2.2.3)<br />
[v2.2.2](https://github.com/AtesComp/rdf-transform/releases/tag/v2.2.2)<br />
[v2.2.1](https://github.com/AtesComp/rdf-transform/releases/tag/v2.2.1)<br />
[v2.2.0](https://github.com/AtesComp/rdf-transform/releases/tag/v2.2.0)<br />
[v2.1.1-beta](https://github.com/AtesComp/rdf-transform/releases/tag/v2.1.1-beta)<br />
[v2.1.0-beta](https://github.com/AtesComp/rdf-transform/releases/tag/v2.1.0-beta)<br />
[v2.0.5-alpha](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.5-alpha)<br />
[v2.0.4-beta](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.4-beta)<br />
[v2.0.3-alpha](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.3-alpha)<br />
[v2.0.2-alpha](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.2-alpha)<br />
[v2.0.1-alpha](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.1-alpha)<br />
[v2.0.0-alpha](https://github.com/AtesComp/rdf-transform/releases/tag/v2.0.0-alpha)

## Release Version Control
To update version information for a new release, search all the files for the term "RDF Transform Version Control".  This should list all files that require updated version control information--a change to the version number or an addition of new version information for a release.

To make a version change, after a version is published for user download, immediately change the version numbering in preperation for the next release. The related project files are:

* pom.xml
* src/main/resources/module/scripts/rdf-transform.js
* src/main/java/org/openrefine/rdf/RDFTransform.java

To release the version, change the following related project files to document the release:

* README.md
* website/index.html
* website/content/home-text.html
* Home.md (this wiki file)

# Sidebar
See the sidebar for links to the various topics.