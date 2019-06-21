The final step of the installation comprises that actual construction of the KaBOB knowledgebase. Using the RDF generated in Step #1 from the relevant ontologies and data sources, this step builds KaBOB in layers by running a succession of forward-chaining rules.

To initiate the KaBOB build, run the following command:

> $ docker run --rm --net blazegraph-net-$KEY --volumes-from kabob_data-$KEY --volumes-from blazegraph-load-requests-$KEY ucdenverccp/kabob:$VERSION sh -c "cd /kabob.git && boot build-kabob-blazegraph"

where,
* $KEY is the user-configurable key that was used in Step #1: RDF Generation, e.g. june2019
* $VERSION is the version of the pre-built KaBOB Docker container to use. Available versions are listed here as well as [here](put dockerhub tag link here).

# Restoring from backup
The build process makes several checkpoint backups during the build. These can be used to restore KaBOB to a previous state if there is an issue with one of the rules. This will hopefully be unnecessary for users, but could be required if developing KaBOB to include new content. Each backup has a unique name. To restore KaBOB to a particular backup, make sure the Blazegraph container is running and execute the following command:

> $ docker exec -ti blazegraph-$KEY sh -c "/usr/bin/restore-from-backup.sh -l $BACKUP_LABEL"

where,
* $KEY is the user-configurable key that was used in Step #1: RDF Generation, e.g. june2019
* $BACKUP_LABEL is the unique name for the backup

By default, the following backup labels are generated during the build:
* _onts_ -- checkpoint after the ontology load
* _post-b_ -- checkpoint after running step_b of the build
* _post-ice_ -- checkpoint after loading the RDF generated in Step #1
* _post-e_ -- checkpoint after running step_e of the build
* _post-g_ -- checkpoint after running step_g of the build
* _post-i_ -- checkpoint after running step_i of the build

