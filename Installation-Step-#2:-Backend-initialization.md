KaBOB uses a triple store implementation to store and serve its representations of biology. The current version of KaBOB uses Blazegraph as its backend, and this step of the build process explains how to set up and launch a Docker container to host Blazegraph.


# Initial launch of the Blazegraph container
To build and launch the Blazegraph container that will be used to host KaBOB, run the following script:

> $ backend/scripts/blazegraph-specific-scripts/step2_blazegraph-setup.sh -k $KEY

where,

* $KEY is the user-configurable key that was used in Step #1: RDF Generation, e.g. _june2019_

Once started, the Blazegraph UI should be available on your host machine at port 8889. If you are building locally, then enter the following into a web browser (and if the host machine is remote, the replace _localhost_ with the URL for the host machine):

> http://localhost:8889

# Re-launching a stopped Blazegraph container
Once built, the Blazegraph container can be stopped and restarted if necessary. To stop the container, execute the following:

> $ docker stop blazegraph-$KEY

where,

* $KEY is the user-configurable key that was used in Step #1: RDF Generation, e.g. _june2019_

To restart the container it must first be removed (note that the actual data in the triple store is stored in a separate volume so that it is safe to remove the container), and then restarted. You can achieve a restart with the following command sequence:

> $ docker rm blazegraph-$KEY <br/>
> $ docker run -d -p 8889:9999 \\ \
       --net blazegraph-net-$KEY \\ \
       --volumes-from blazegraph-data-$KEY --volumes-from kabob_data-$KEY --volumes-from blazegraph-load-requests-$KEY \\ \
       --name blazegraph-$KEY ccp/blazegraph:v2.1.4

