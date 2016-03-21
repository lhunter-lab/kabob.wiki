The Knowledgebase depends on the [datasources][github-ds] project for the data
sets from which it is built.  This library produces for each source a file
containing RDF triples, the format used by the Knowledgebase to represent the
knowledge that it contains.

It includes support for many more datasources than are consumed by the
Knowledgebase, some of which are very large.  It is more efficient to process
only those sources that are of interest, and for which the Knowledgebase has
rules.  For sources that support it, the [datasource][github-ds] library also
provides options to constrain the triples that are produced to a particular set
of [NCBI taxonomy][ncbi-taxon] IDs.  Please refer to the
[datasource][github-ds] project [readme][github-ds-rm] for details of the
options provided by the [datasource][github-ds] download scripts.

Subsets of the these sources may be used to build a Knowledgebase of a
particular shape.  Each source has a unique identifier and these are used below
to describe the sets needed to build a Knowledgebase instance with a particular
focus.

Human-only:
- HGNC
- NCBIGENE_GENEINFO
- NCBIGENE_REFSEQUNIPROTCOLLAB
- PR_MAPPINGFILE
- UNIPROT_IDMAPPING
- UNIPROT_SWISSPROT
- UNIPROT_TREMBL_SPARSE

Human and model-organisms:
- HGNC
- HOMOLOGENE
- MGI_ENTREZGENE
- MGI_MRKLIST
- NCBIGENE_GENEINFO
- NCBIGENE_REFSEQUNIPROTCOLLAB
- RGD_GENES
- PR_MAPPINGFILE
- UNIPROT_IDMAPPING
- UNIPROT_SWISSPROT
- UNIPROT_TREMBL_SPARSE

In addition to these &quot;core&quot; files, additional relationships can be
constructed from the &quot;supplementary&quot; sources listed below.  Select as
appropriate for your use case.

- DRUGBANK
- GOA
- IREFWEB
- PHARMGKB_DISEASE
- PHARMGKB_DRUG
- PHARMGKB_GENE

At present, the data source files must be downloaded separately (using the
[datasources][github-ds] scripts); they are not integrated into the automated
build of the Knowedlgebase.  These scripts allow one to specify the identifiers
of the files to be processed as a comma-separated list.  For example:

    $ cd ../datasource.git
    $ ./datasource-rdfizer/scripts/download-datasources-and-generate-triples.sh \
        -d $KB2DATDIR/ice \
        -r $KB2DATDIR/rdf \
        -m \
        -i UNIPROT_IDMAPPING,UNIPROT_SWISSPROT,UNIPROT_TREMBL_SPARSE,DRUGBANK,GOA

Some of the datasources are quite large and will take some time to download and
be converted into triples.  If you're connecting to your Knowledgebase server
using SSH, you may want to run this step in `tmux` or `screen`.

[github-ds]: https://github.com/UCDenver-ccp/datasource
[github-ds-rm]: https://github.com/sinistral/ucdenver-ccp-datasource/blob/master/README.md
[ncbi-taxon]: http://www.ncbi.nlm.nih.gov/taxonomy/