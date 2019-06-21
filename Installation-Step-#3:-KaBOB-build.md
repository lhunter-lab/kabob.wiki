The final step of the installation comprises that actual construction of the KaBOB knowledgebase. Using the RDF generated in Step #1 from the relevant ontologies and data sources, this step builds KaBOB in layers by running a succession of forward-chaining rules.

To initiate the KaBOB build, run the following command:

> backend/scripts/blazegraph-specific-scripts/step3_build-kabob.sh -v $VERSION -k $KEY sh -c "cd /kabob.git && boot server --blazegraph -n kabobhuman build-kabob-blazegraph"