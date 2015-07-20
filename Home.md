# Introduction to GO annotation extension relations

(Please note that documentation here has a technical focus and may not be complete.  Original documentation still lives on the [GOC wiki]()

Many groups carrying out GO annotation restrict the meaning of GO terms used in annotation using annotation extensions (for full details please see [Publication](). These extend a GO term with a relation and an object class.  So, for example, rather than just asserting that a gene product is involved in 'sodium ion export from cell' a curator can record which cell type this occurs in as: 'occurs in' (some) 'motor neuron'.  Object classes may refer to a wide range of different types including cells, chemicals, proteins, genes, cellular components. 
 Many of the relations used are also used by other OBO ontologies, and most are used in the full version of the gene ontology [go-plus.owl](http://geneontology.org/page/download-ontology#Currently_available), although some are specific to annotation extension.  Using the same relations as in the full version of GO is critical to the proper interpretation of annotation extensions.  So, a query of a combined for proteins involved in processes occuring in motor neurons can find both the above annotation and annotations to processes that the ontology records as occuring in motor neurons.


## Maintenance of annotation extension relation

Most annotation extension relations are shared with the full version of GO, but even these have some attached axioms that are specific for annotation extensions.  We maintain all GO specific relations (but see #46), and GO specific axioms on external relations in [gorel-edit.owl](http://viewvc.geneontology.org/viewvc/GO-SVN/trunk/ontology/extensions/gorel-edit.owl?view=log).  This OWL file imports relations from the [obo relations ontology](https://github.com/oborel/obo-relations).  All relations used in annotation extension are *direct* sub relations (sub objectProperties) of a fake grouping relation 'annotation extension relation'.  A [Jenkins-based build process](http://build.berkeleybop.org/view/GO/job/build-go-relations/) uses the OWL-API module extraction with this relation as a seed, to produce two files of relations: [gorel.obo]() and [gorel.owl]().  The nature of module extraction means that these files contain many more relations than are actually used in annotation extension.

## Annotation 

## Checking pipelines

Annotation extension are checked 

## GO specific axioms and thei







Semi-automated documentation of individual relations, including usage examples, can be found here https://github.com/geneontology/annotation_extensions/tree/master/doc


## Anno