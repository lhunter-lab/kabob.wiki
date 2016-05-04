# How to add a new data source to KaBOB

Adding a new data source to KaBOB is a straightforward, though multi-step procedure. From a high level, the integration process requires translating the data source into a format that can be loaded into a triple store and then writing forward chaining rules that process the data source to generate formal representations of the biology that are modeled by the data source. The underlying design of KaBOB requires that the [information content entities](http://www.ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000030) (to use parlance from the [Information Artifact Ontology](https://github.com/information-artifact-ontology/IAO)) for a given data source be distinct from the biological representations modeled by that datasource. KaBOB refers to the information content entity (ICE) space as ICE-world, and the biological representation space as BIO-world.

## Generating ICE representation of a data source
Although data sources released as RDF are becoming increasingly prevalent, it is likely the case that the data source to be integrated is not available as RDF natively. The [UCDenver-ccp/datasource](https://github.com/UCDenver-ccp/datasource) project was developed to facilitate the translation of typical data source file formats, e.g. tab-delimited text files, into a common RDF representation suitable for inclusion into KaBOB's ICE-world. The recommended method for importing a new data source into ICE-world is to extend one of the base file parser classes, e.g. [SingleLineFileRecordReader](https://github.com/UCDenver-ccp/datasource/blob/master/datasource-fileparsers/src/main/java/edu/ucdenver/ccp/datasource/fileparsers/SingleLineFileRecordReader.java) for a data file that represents one record per line in the file. Once implemented, the file parser can be consumed by the RDF generator within the UCDenver-ccp/datasource project to produce ICE-compliant RDF.

A more detailed tutorial on file parser implementation is warranted here. For now, please see the many example file parsers in the datasource project. 

## Adding a new data source to the foundation of KaBOB's BIO-world
Once a data source has been imported into ICE-world, translation to BIO-world is mediated through various forward chaining rules that are used at various points during the KaBOB build process. Depending on the content of the data source being imported, rules will need to be written for some or all the build steps. Note that adding a new data source to KaBOB will often require a complete rebuild of the knowledge base, depending on the build steps to which rules are added.

The following sections explain the various categories of KaBOB build rules and when a particular rule is required for a novel data source. The rules describe here are used to build the foundation of KaBOB's BIO-world. Any additions/alterations of these rules typically require a complete rebuild of a KaBOB knowledge base. 

### ID-typing rules
**Description** The [id-typing rules](https://github.com/UCDenver-ccp/kabob/tree/master/kabob-build/src/main/resources/edu/ucdenver/ccp/kabob/build/rules/id_typing) are used to link an ICE identifier for a given data source to the ontology class of the entity for which the ICE identifier represents. These linkages are made using the *kiao:denotesSubClassOf* predicate.

**Required?** An id-typing rule is required for any data source that defines some kind of bioentity, e.g. gene, protein, drug, etc. If the records in the data source represent a particular bioentity, then an id-typing rule is required. If the records in a data source merely reference bioentities that are defined elsewhere (in other databases), then no id-typing rule needs to be written. For example, the UniProt SwissProt database is a primary source of protein information (as it defines proteins and details their attributes), and necessitates an id-typing rule. The separate identifier mapping file made available on the UniProt FTP site, in contrast, does not define new bioentities but instead references entities that are defined by UniProt and many other resources, and therefore does not require an id-typing rule.

**Example**
The id-typing rule for UniProt SwissProt links the relevant UniProt ICE identifier to the *CHEBI:protein* concept using the *kiao:denotesSubClassOf* relation:

```clojure
`{:name "uniprot-primary-accession-id-type"
 :head ((?/ice kiao/denotesSubClassOf obo/CHEBI_36080)) ; CHEBI:protein
  :body
  ((_/f kiao/hasTemplate
        iaouniprot/UniProtFileRecord_primaryAccessionDataField1)
   (_/f obo/IAO_0000219 ?/ice))} ; IAO:denotes
```

### ID exact match rules
**Description** Biological databases are replete with redundantly defined entities. For example, human genes are defined both by the [NCBI gene](http://www.ncbi.nlm.nih.gov/gene) data source as well as the [HGNC](http://www.genenames.org/) data source. KaBOB consolidates redundantly defined entities so that BIO-world contains only a single representation for a given entity. This consolidation is achieved through rules that link ICE identifiers that represent the same entity using the *skos:exactMatch* relation to indicate that the linked identifiers are an exact match (or rather that the entities that they represent are an exact match).

**Required?** The id-exact-match rules typically reference cross-reference information from biological databases. Unlike the id-typing rules, the id-exact-match rules do not require the data source to define an entity. They can be written based on files that simply reference identifiers, e.g. the UniProt ID mapping data source. Note, however, that care should be taken to ensure that the entities being consolidated are truly *exact* matches.

**Example**
Below is a sample id-exact-match rule that links the HGNC gene symbol (which is unique among human genes and therefore can be used as a unique identifier) with its corresponding NCBI Gene ICE identifier using *skos:exactMatch* based on information from the HGNC data source.

```clojure
`{:name "hgnc-symbol-eg-id-exact-mapping"
  :head ((?/hgncSymbolIce skos/exactMatch ?/egIce))
  :body
  (~@(kabob/rtv _/record
        iaohgnc/HgncDownloadFileData_hgncGeneSymbolDataField1 ?/hgncSymbolIce
        iaohgnc/HgncDownloadFileData_entrezGeneIDDataField1  ?/egIce))}
```


## Building biological representations from a data source
Once the foundational entities for a novel data source have been represented within BIO-world via the id-typing and id-exact-match rules, then the knowledge base is primed for the representation of the relations between the entities in the new data source. These relations are also implemented as forward chaining rules as described above. Examples of these *ice-to-bio* rules currently in use can be found [here](https://github.com/UCDenver-ccp/kabob/tree/master/kabob-build/src/main/resources/edu/ucdenver/ccp/kabob/build/rules/ice_to_bio). 

A tutorial on rule writing and a detailed description of rule construction is still needed.