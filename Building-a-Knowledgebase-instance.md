### Prerequisites

[Java][java], at least version 8, is required.  The scripted build process
assumes a GNU/Linux system with a local installation of [Allegrograph][agraph],
[Franz, Inc][franz-inc]'s semantic graph database.

### Installation

Bootstrapping a new instance of the Knowledgebase requires two [CCP][ccp]
projects: the [Knowledgebase][github-kb] itself, and the
[datasource][github-ds] project that is used to download and parse the data
upon which the Knowledgebase will be built.

Check out and install each using the Maven scripts, e.g.:

    $ git clone https://github.com/UCDenver-ccp/datasource datasource.git
    $ git clone https://github.com/UCDenver-ccp/kabob kabob.git
    $ cd datasource.git
    $ mvn clean install
    $ cd ../kabob.git
    $ mvn clean install

Maven will retrieve all of the required dependencies and install the JAR
artefacts for each project into the local artefact cache.

### Ontology and datasource retrieval and processing

The first step toward a build is to retrieve the ontologies that form the
scaffolding upon which the Knowledgebase is built.  Please note that the script
that downloads the ontologies requires full path names.

    $ export KB2DATDIR=~/tmp/kb2-dat/
    $ mkdir -p $KB2DATDIR
    $ ./scripts/download/download-ontologies.sh $KB2DATDIR/ontology-download-log $KB2DATDIR/ontology

Thereafter, download the
[datasources that are appropriate](/UCDenver-ccp/kabob/wiki/Datasources) for
the use case for which the Knowlegebase is being built, and put these in a
location that will be avilable to the Knowledgebase build.

### Database setup

Create a new system user (`agraph`) that will be used to run Allegrograph and
its associated toolchain.  Install [Allegrograph][agraph], either by purchasing the
full version or by obtaining a short-term evaluation copy of the full version from 
their sales group (sales@franz.com) and create:

* a database user that will be used to programmatically access the repository,
  and
* a repository to contain the Knowledgebase data.

Grant the user read access to the repository.

The build process enriches the knowledge in the store by generating new data
using the Knowledgebase rules.  This process will read from the store using the
user that was created above, but - for performance reasons - it uses the
database's own loader to add this new knowledge to the repository.

Allegrograph's loader must be run using the same user as the database server.
In our CCP build environment these are different users, and the build scripts
take this into account by using
[passwordless ssh](https://www.debian.org/devel/passwordlessssh) to execute
commands as the database/loader user (which is assumed to be `agraph`).  Ensure
that your build user can execute commands as the `agraph` user without being
prompted for a password; for example:

    $ ssh agraph@localhost "whoami; date"


### Build

With the data prepared and the database ready to receive it, a build of the
Knowledgebase can finally start.  The build is parameterized to allow the
datasource file locations and database configuration to be specific to an
environment.  These parameters are specified using environment variables.  The
required configuration will look something like:

    chmod 755 scripts/*.sh

    export PLATFORM_MAVEN=/usr/bin/mvn
    export PLATFORM_ALLEGROGRAPH_HOME=/path/to/allegrograph-home
    export PLATFORM_ALLEGROGRAPH_PORT=10035
    export PLATFORM_DATASOURCE_OWL_DIR=/path/to/downloaded/ontologies
    export PLATFORM_DATASOURCE_ICE_DIR=/path/to/triplified/datasources

    export KB_INSTANCE_URL=http://localhost:${PLATFORM_ALLEGROGRAPH_PORT}
    export KB_INSTANCE_USER=db-user
    export KB_INSTANCE_PASS=db-pass
    export KB_INSTANCE_NAME=kb
    export KB_INSTANCE_DATA_DIR=/path/to/tmp/$KB_INSTANCE_NAME

And now, all that remains is to start the build:

    ./scripts/build-from-scratch.sh

[agraph]: http://allegrograph.com/allegrograph/
[ccp]: http://compbio.ucdenver.edu/Hunter_lab/
[franz-inc]: http://franz.com/
[github-ds]: https://github.com/UCDenver-ccp/datasource
[github-kb]: https://github.com/UCDenver-ccp/kabob
[java]: http://java.com/
[ncbi-taxon]: http://www.ncbi.nlm.nih.gov/taxonomy/