```sparql
select ?ont ?date ?version_iri
{
  ?ont rdf:type owl:Ontology .
  OPTIONAL {
     ?ont <http://www.geneontology.org/formats/oboInOwl#date> ?date .
  }
  OPTIONAL {
     ?ont owl:versionIRI ?version_iri .
  }
}
```

## Example output:
| ont | date | version_iri |
| ----- | -------| ----- |
| obo:bfo.owl	|	| http://purl.obolibrary.org/obo/bfo/2.0/bfo.owl |
| obo:chebi.owl	| 01:07:2017 02:43	| http://purl.obolibrary.org/obo/chebi/153/chebi.owl |
| obo:cl.owl	|	| http://purl.obolibrary.org/obo/cl/releases/2017-04-14/cl.owl |
| obo:doid.owl|	13:06:2017 12:30|	 http://purl.obolibrary.org/obo/doid/releases/2017-06-13/doid.owl |
| obo:ncbitaxon.owl	||	 http://purl.obolibrary.org/obo/ncbitaxon/2017-05-03/ncbitaxon.owl|
| obo:go.owl	||	 http://purl.obolibrary.org/obo/go/releases/2017-07-13/go.owl|
| obo:mop.owl	||	 http://purl.obolibrary.org/obo/mop/releases/2014-09-03/mop.owl|
| obo:pato.owl	|12:09:2016 15:47|	 http://purl.obolibrary.org/obo/pato/releases/2017-07-10/pato.owl|
| obo:po.owl	||	 http://purl.obolibrary.org/obo/po/releases/2017-02-02/po.owl|
| obo:pr.owl	|11:02:2017 09:20|	 http://purl.obolibrary.org/obo/pr/52.0./pr.owl|
| obo:ro.owl	||	 http://purl.obolibrary.org/obo/ro/releases/2017-06-15/ro.owl|
| obo:so.owl	|22:06:2017 11:17|	 http://purl.obolibrary.org/obo/so/so-xp/releases/2015-11-24/so-xp.owl/so.owl|
| http://purl.obolibrary.org/obo/uberon/ext.owl	||	 http://purl.obolibrary.org/obo/uberon/releases/2017-05-29/ext.owl|
| obo:hp.owl	||	 http://purl.obolibrary.org/obo/hp/releases/2017-06-30/hp.owl|
| obo:mi.owl	|05:07:2017 10:32	| http://purl.obolibrary.org/obo/mi/releases/2017-07-13/mi.owl|
| obo:behavior.owl	||	 http://purl.obolibrary.org/obo/behavior/2015-10-24/behavior.owl|
| ccp:ccp-extensions.owl||		|
| http://www.w3.org/ns/oa#||		 http://www.openannotation.org/spec/core/20130208/oa.owl|
| http://www.reactome.org/biopax/61/48887||		|
