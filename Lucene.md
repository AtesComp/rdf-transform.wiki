# Lucene Document Database

Lucene is a "document" database used to help RDF Transform manage ontology information used to construct the RDF transforms for projects.

OpenRefine contains a cache directory (.../openrefine/cache) that RDF Transform uses to stores its Lucene Index. The directory contains a "VocabulariesMeta.json" file that holds the working copy of the RDF Transform global vocabularies. When RDF Transform is initialized during startup, this file is created if not present and adds these "default" vocabularies to the Lucene store. When you add additional ontologies, this file and the Lucene store is updated.

## Predefined Namespaces
The "VocabulariesMeta.json" file is pulled from the Predefined Namespaces file
```
.../openrefine/extensions/rdf-transform/module/MOD-INF/classes/files/PredefinedVocabs
```
containing the Prefix, Namespace, and URL of Namespace. You can update your own default vocabularies by modifying the "PredefinedVocabs" file and deleting the "VocabulariesMeta.json" file.

## Lucene Storage
The RDT Transform's cache directory
```
.../openrefine/cache/rdf-transform 
```
contains the Lucene storage data files.

The cache directory (above) can be deleted between runs as it will be recreated on the next initialization. This results in a longer initialization as it retrieves the ontologies and populates the store. Once the cache is created, initialization will shorten for subsequent runs.

If the Lucene store becomes corrupted, deleting the cache directory is a suggested method of recovery.