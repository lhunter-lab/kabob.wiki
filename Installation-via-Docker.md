The recommended installation makes use of a [pre-built Docker container]() that has all required dependencies installed.

Building an instance of KaBOB is done in three consecutive steps.

# Step 1: RDF Generation
In this step, the build process downloads sources of molecular biology information and generates corresponding RDF where necessary. KaBOB makes use of many publicly-available sources of information. Due to licensing restrictions, the build process downloads the sources of information locally and converts them to RDF. In the future, KaBOB may distribute the generated RDF directly. Note that the process of converting the raw source files to RDF is inherently fragile. The formats of the files that are downloaded are sometimes altered, which can break the RDF generation machinery. If you find that a file has been altered, please [submit an issue request](https://github.com/UCDenver-ccp/kabob/issues) and we will do our best to implement a fix.

## Initiate RDF generation
1. Manually download the DrugBank full database XML file. Doing so requires logging into your DrugBank account (which is why this step cannot be automated). Unzip the download and place the `full database.xml` file into a directory of your choosing (referred to as _/path/to/drugbank/_ in subsequent steps).
2. Manually download the PharmGKB relationships file. Downloading this file used to require a license which kept it from being downloaded automatically. A future release of KaBOB may not require this particular manual step. Unzip the download and place the `relationships.tsv` file in a directory of your choosing (referred to as _/path/to/pharmgkb/_ in subsequent steps).
2. Clone this repository to a machine that has Docker installed and initiate RDF generation using the following commands:

> $ git clone --branch bg-integration https://github.com/UCDenver-ccp/kabob.git ./kabob.git <br/>
> $ cd kabob.git <br/>
> $ backend/scripts/step1_rdf-gen.sh -v $VERSION -k $KEY -c $NUM_PROC -d /path/to/drugbank/full\ database.xml -p /path/to/pharmgkb/relationships.tsv <br/>

where,
* $KEY is a user-configurable key that will be used to mark Docker containers for a specific build, e.g. `june2019`. Keys should not include spaces.
* $VERSION is the version of the pre-built KaBOB Docker container to use. Available versions are listed [here](https://github.com/UCDenver-ccp/kabob/releases) as well as [here](put dockerhub tag link here).
* $NUM_PROC is an integer (1-5) representing the number of Docker containers to use for RDF generation. A value of 1 will cause RDF generation to process each resource serially, while a value of 5 will parallelize the RDF generation process to some degree. Note that disk I/O is likely the limiting factor (not compute power) when considering parallelizing the RDF generation process.

## Monitor RDF generation
Expect the RDF generation process to take a significant amount of time (hours). Some of the files that are processed are large. Keep in mind that the total RDF generation time will include the time to both download and process the files. 

If you would like to track the RDF generation process and/or examine the generated RDF, you may do so with the following command:

> $ docker run --rm -ti --volumes-from kabob_data-$KEY ucdenverccp/kabob:$VERSION bash

Once inside the container, you can find relevant files (as they are downloaded and processed) in the following directory structure:

* `/kabob_data/logs` -- log files for the RDF generation process(es)
* `/kabob_data/ontology` -- raw and processed ontology files
* `/kabob_data/raw` -- raw downloads from various sources (these are the files that will be converted to RDF)
* `/kabob_data/rdf` -- RDF representations of the raw downloaded files found in `/kabob_data/raw`

# Re-running failed RDF generation processes
At the completion of the RDF generation, the system will output to the console a message indicating that is is checking for failed RDF generation processes. If all has gone well, no failed processes will be listed. In the event that there are failed processes, they will fall under two categories:
1. Processes that failed during the file download due to the server resetting the connection. This happens occasionally, and these processes typically run successfully if restarted (see below for instructions on how to restart a failed process).
2. Processes that failed after the download and during the RDF generation itself. This also happens occasionally as file formats and content change over time. Unfortunately, these errors require fixes to the underlying file parsing code. If you encounter this type of failure, please [submit an issue request](https://github.com/UCDenver-ccp/kabob/issues).

To re-run a failed RDF generation process, execute the following command:
> backend/scripts/util/single-datasource-ice-rdf-gen.sh $KEY $VERSION $DATA_SOURCE

where,
* $KEY and $VERSION are the same as described above, and
* $DATA_SOURCE is the data source key that appears in the error message, e.g. RNACENTRAL_ID_MAPPING, DRUGBANK, NCBIGENE_GENEINFO, etc.

Note, it may be necessary to manually remove any partially downloaded files if a process needs to be restarted. To do so, login to the container using the command shown above in the _Monitor RDF generation_ and remove the download file and its corresponding _.ready_ file in `/kabob_data/raw/`.

