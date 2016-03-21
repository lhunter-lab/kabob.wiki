The Knowledgebase depends on the [datasources] project for the data sets from which it is built.  Only some of the sources vended by this project are usable by the Knowledgebase, and different subsets may be used to build a Knowledgebase of a particular shape.  Each source has a unique identifier and these are used below to describe the sets needed to build a Knowledgebase instance.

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

In addition to these &quot;core&quot; files, additional relationships can be constructed from the &quot;supplementary&quot; sources listed below.  Select as appropriate for your use case.

Supplementary resources:
- DRUGBANK
- GOA
- IREFWEB
- PHARMGKB_DISEASE
- PHARMGKB_DRUG
- PHARMGKB_GENE

At present, the data source files must be downloaded separately (using the [datasources] scripts); they are not integrated into the automated build of the Knowedlgebase.  These scripts allow one to specify the identifiers of the files to be processed as a comma-separated list.  For example:

    $ cd ../datasource.git
    $ ./datasource-rdfizer/scripts/download-datasources-and-generate-triples.sh \
        -d $KB2DATDIR/ice \
        -r $KB2DATDIR/rdf \
        -m \
        -i UNIPROT_IDMAPPING,UNIPROT_SWISSPROT,UNIPROT_TREMBL_SPARSE,DRUGBANK,GOA

Some of the datasources are quite large and will take some time to download and
be converted into triples.  If you're connecting to your Knowledgebase server
using SSH, you may want to run this step in `tmux` or `screen`.

[datasources]: https://github.com/UCDenver-ccp/datasource