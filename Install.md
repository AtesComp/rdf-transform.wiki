# Prerequisites #
Java and OpenRefine must be installed.
* Java 11 to 17 (see notes below and [Java JDKs...](#java-jdks-jres-and-jvms-oh-my))
* OpenRefine 3.6.x to 3.7-SNAPSHOT (as of 11/08/2022)

**NOTE**: The author has tested RDF Transform using OpenJDK 11 and OpenJDK 17.<br />
**NOTE**: For Java Standard Editions after Java 8, you cannot install the JRE separate from the JDK unless you use a site like [JustJ](https://www.eclipse.org/justj/) and their [JRE Downloads](https://download.eclipse.org/justj/jres/).  RDF Transform has not been tested using JustJ installs and is beyond the scope of this project.

Additionally, if you need to compile, you will need Maven.
* Java JDK 11 to 17
* Apache Maven 3.6 or better
* OpenRefine 3.x-SNAPSHOT Source (optional)

# From Compiled Release #
The compiled release file is the "Easy Button" to get RDF Transform installed as an extension to OpenRefine.  Follow these instructions to get it running.

<ol>
<li>If it does not exist, create a folder named <b>extensions</b> under your user workspace directory for OpenRefine. The workspace should be located in the following places depending on your operating system (see the <a href=https://github.com/OpenRefine/OpenRefine/wiki/FAQ-Where-Is-Data-Stored>OpenRefine FAQ</a> for more details):
  <ul>
  <li>Linux <code>~/.local/share/OpenRefine</code></li>
  <li>Windows <code>C:/Documents and Settings/&lt;user&gt;/Application Data/OpenRefine</code> OR <code>C:/Documents and Settings/&lt;user&gt;/Local Settings/Application Data/OpenRefine</code></li>
  <li>Mac OSX <code>~/Library/Application Support/OpenRefine</code></li>
  </ul>
As an alternative (but not recommended), use the OpenRefine application's extensions directory instead.</li>
<li>Unzip the downloaded release (ensuring it is a <code>rdf-transform-x.x.x.zip</code> and <b>not</b> a source code <code>.zip</code> or <code>.tar.gz</code>) in the <b>extensions</b> folder (within the directory of step 1). This will create an <b>rdf-transform</b> directory containg the extension.</li>
<li>Start (or restart) OpenRefine (see the <a href=https://github.com/OpenRefine/OpenRefine/wiki/Installation-Instructions#release-version>OpenRefine User Documentation</a>)</li>
</ol>

**NOTE**: It is recommended that you have an active Internet connection when using the extension as it can download ontologies from specified namespaces (such as rdf, rdfs, owl and foaf) to supplement property selection. You can (re)add namespaces and specify whether to download the ontology (or not) from the namespace declaration URL. If you must run OpenRefine from an offline location, you can copy the ontologies to files in your offline space and use the "from file" feature to load the ontologies.

# From Source - Build #
Source code...for those of you who want more depth...to ply the inner workings of OpenRefine.  You still need to install it to test and debug any modifications, so here are those complete instructions.

**NOTE**: If you have previously installed the extension, you will need to replace it in the **extensions** directory with the newly built version, e.g., delete rdf-transform directory in the **extensions** directory and unzip the new file there.

## TL;DR: ##
Short:
```
git clone https://github.com/AtesComp/rdf-transform
cd rdf-transform
mvn clean install -U
mvn compile
mvn assembly:single
rm -rf ~/.local/share/openrefine/extensions/rdf-transform*
unzip target/rdf-transform-x.x.x.zip -d ~/.local/share/openrefine/extensions
~/path/to/openrefine/refine
```
Long:
```
mkdir OpenRefineExtensions
cd OpenRefineExtensions
git clone https://github.com/AtesComp/rdf-transform
cd ..
git clone https://github.com/OpenRefine/OpenRefine
cd OpenRefine
./refine clean
./refine build
# The following JAVA_HOME env var may not be required for the "mvn" command.
# It is here for completeness due to Mavens need for the "javadoc" command.
JAVA_HOME=$(readlink -f /usr/bin/javadoc | sed "s:/bin/javadoc::") mvn package -DskipTests=true
tar -xvf packaging/target/openrefine-linux-3.9-SNAPSHOT.tar.gz -C target/ --strip-components 4 openrefine-3.9-SNAPSHOT/webapp/WEB-INF/lib/openrefine-main.jar

cd ../OpenRefineExtensions/rdf-transform
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../../OpenRefine/main/target/openrefine-main-sources.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../../OpenRefine/modules/core/target/openrefine-core.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/
mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../../OpenRefine/modules/grel/target/openrefine-grel.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/
mvn clean compile
mvn assembly:single
rm -rf ~/.local/share/openrefine/extensions/rdf-transform*
unzip target/rdf-transform-x.x.x.zip -d ~/.local/share/openrefine/extensions
cd ../../OpenRefine
./refine
```

## Short Steps ##
A local project repository (see the "project-repository" directory) contains an OpenRefine jar file ready for use by the maven compile process.  If you want or need to compile OpenRefine, see the [Long Steps](#long-steps) below to create the OpenRefine jar file.

1. From some top level development directory, create a local repository for this RDF Transform extension:
    * Clone the extension at the top level development directory where you want the /rdf-transform sub-directory:
      - `git clone https://github.com/AtesComp/rdf-transform`
2. Compile the RDF Transform extension:
    * Change directories to the RDF Transform extension:
      - `cd rdf-transform`
    * Clean and update extension's dependencies:
      - `mvn clean install -U`
    * Compile the extension's dev environment:
      - `mvn compile`
    * Assemble the extension:
      - `mvn assembly:single`
    * Copy and unzip the `target/rdf-transform-x.x.x.zip` file in the **extensions** directory as documented in [From Compiled Release](#from-compiled-release) above

## Long Steps ##
Sometimes you just have to do everything yourself.  If you want or need to compile OpenRefine, then you'll probably want to create the jar file for RDF Transform to match.  From the **Short Steps**, you'll notice these instructions have two inserted steps between 1 and 2.

1. From some top level development directory, create a local repository for this RDF Transform extension:
    * At the top level development directory, make the OpenRefine Extensions directory--where you want the /rdf-transform sub-directory:
      - `mkdir OpenRefineExtensions`
      * Change directories to the OpenRefine Extensions directory:
        - `cd OpenRefineExtensions`
    * Clone the extension in the the OpenRefine Extensions directory--where you want the /rdf-transform sub-directory:
      - `git clone https://github.com/AtesComp/rdf-transform`
    * Alternatively, to update an existing clone, in the /rdf-transform directory:
      * Change directories to the RDF Transform development directory:
        - `cd rdf-transform`
      * Update the code:
        - `git pull` (or `git fetch --all; git reset --hard; git pull` for a forced refresh)
      * Change directories to the top level development directory:
        - `cd ../..`
2. Prepare the OpenRefine jar file:
    * Clone OpenRefine from the same top level development directory to create a local repository:
      - `git clone https://github.com/OpenRefine/OpenRefine`
    * Create the OpenRefine jar:
      * Change directories to OpenRefine:
        - `cd OpenRefine`
      * Clean OpenRefine's dev environment:
        - `./refine clean`
      * Build OpenRefine:
        - `./refine build`
      * Build the OpenRefine jar:
        - `mvn package -DskipTests=true` (builds the current version)
        - OR `JAVA_HOME=$(readlink -f /usr/bin/javadoc | sed "s:/bin/javadoc::") mvn package -DskipTests=true`
      * Among many other things, this builds the needed jar files:
        - openrefine-main.jar (stored in the Linux packaging target)
        - openrefine-core.jar (readily accessible)
        - openrefine-grel.jar (readily accessible)
      * Extract the openrefine-main.jar from the Linux packaging target:
        - `tar -xvf packaging/target/openrefine-linux-3.9-SNAPSHOT.tar.gz -C target/ --strip-components 4 openrefine-3.9-SNAPSHOT/webapp/WEB-INF/lib/openrefine-main.jar`
      * Change directories up one level:
        - `cd ..`
3. Process the OpenRefine jar file for the RDF Transform extension:
    * Change directories to the RDF Transform extension:
      - `cd OpenRefineExtensions/rdf-transform`
    * Adjust the `pom.xml` file to use the proper OpenRefine version id
    * Install the OpenRefine jars in the Maven library for RDF Transform:
      - `mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../OpenRefine/main/target/openrefine-main.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/`
      - `mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../../OpenRefine/modules/core/target/openrefine-core.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/`
      * `mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=../../OpenRefine/modules/grel/target/openrefine-grel.jar -DcreateChecksum=true -DlocalRepositoryPath=./project-repository/`
4. Compile the RDF Transform extension:
    * Clean and update extension's dependencies:
      - `mvn clean install -U`
    * Compile the extension's dev environment:
      - `mvn compile`
    * Assemble the extension:
      - `mvn assembly:single`
    * Copy and unzip the `target/rdf-transform-x.x.x.zip` file in the **extensions** directory as documented in [From Compiled Release](#from-compiled-release) above

# Java JDKs, JREs, and JVMs! Oh, My! #

Java does not supply simple JRE installs for versions after 8 (1.8), so you might want to create your own.

You can create your own JRE from a late model JDK install (9+) by performing the following command:
```
jlink --compress=2 --strip-debug --add-modules=java.base,java.compiler,java.datatransfer,java.logging,java.desktop,java.instrument,java.management,java.management.rmi,java.naming,java.net.http,java.prefs,java.rmi,java.scripting,java.se,java.security.jgss,java.security.sasl,java.smartcardio,java.sql,java.sql.rowset,java.transaction.xa,java.xml,java.xml.crypto --output ~/JRE
```
Change `~/JRE` to whatever directory you like (it will create it if it doesn't exist).

The `--add-modules` parameters get its modules from:
```
java --list-modules
```
using whatever Java version you are currently using. The `jlink` command is just using the listed "java" modules and ignoring the "jdk" modules.

You can run OpenRefine using this newly created JRE directory by setting the JAVA_HOME environment variable to it and running the OpenRefine script file. A one-liner for Linux, while in the OpenRefine directory, is:
```
export JAVA_HOME=~/JRE; ./refine
```

To recreate the JRE, remove the JRE directory, adjust the `jlink` command, and re-execute it. For Linux, to remove the JRE directory, do:
```
rm -rf ~/JRE
```
