There are several ways to query KaBOB once it has been built. This wiki page details a few examples. Note, before submitting queries to Blazegraph, it is worth reading the [Blazegraph documentation regarding ordering of SPARQL statements](https://wiki.blazegraph.com/wiki/index.php/SPARQL_Order_Matters).

There are some example queries on the [Sample Queries wiki page](https://github.com/UCDenver-ccp/kabob/wiki/Sample-Queries).

# Query via the Blazegraph UI
Perhaps the easiest way to query KaBOB is to use the built-in Blazegraph UI. This is a straight forward way to test queries. It is recommended to use the _LIMIT_ operator when experimenting with queries in the Blazegraph UI, e.g. _LIMIT 100_, to restrict the number of results that are returned.

To query KaBOB using the Blazegraph UI, visit the UI URL in a web browser, e.g. http://url/to/host:8889, where _url/to/host/_ is the URL to the machine hosting your Blazegraph instance (i.e. the machine running Docker). 

![Blazegraph Welcome Screen](https://github.com/UCDenver-ccp/kabob/raw/bg-integration/doc/wiki/images/bg-welcome.png)

Visit the Blazegraph Namespace screen, and click the _Use_ link for the relevant namespace that you would like to query. By default the _kabobhuman_ namespace is created during the KaBOB build process.

![Blazegraph Welcome Screen](https://github.com/UCDenver-ccp/kabob/raw/bg-integration/doc/wiki/images/bg-namespace.png)

Then, visit the Blazegraph Query screen and input your query and click on _Execute_. When complete, query results will appear below the _Execute_ button.

![Blazegraph Welcome Screen](https://github.com/UCDenver-ccp/kabob/raw/bg-integration/doc/wiki/images/bg-query.png)

# Query via the KaBOB Clojure Boot script
The Clojure Boot script in this KaBOB project has a _query_ task included. To run, you will need to have a few dependencies installed locally.
* Java 8
* Leiningen
* Clojure Boot

Obtain a copy of this repository, using _git clone_ or by downloading and unpacking the [current release](https://github.com/UCDenver-ccp/kabob/releases), e.g.

> git clone https://github.com/UCDenver-ccp/kabob.git ./kabob.git

Install the KaBOB project by running the following from inside the base directory of the KaBOB project:
> cd kabob.git \
lein install

Then, the system is ready to submit queries. Queries can be submitted directly as part of the command, or can be read from a file. Query results will be printed to the console, so it may be advisable to use the _LIMIT_ operator depending on the number of expected results.

To submit a query as part of the command, execute the following:

> boot query -b -n $NAMESPACE -l http://$URL:8889 -u $USERNAME -p $PASSWORD -q $QUERY

where,
* $NAMESPACE is the repository to query, use _kabobhuman_ by default
* $URL is the URL for the machine hosting Blazegraph (the machine running Docker)
* $USERNAME is the Blazegraph username to use (currently _admin_ is the default. An read-only user will be added in the future)
* $PASSWORD is the Blazegraph user password (currently _admin_ is the default. An read-only user will be added in the future)
* $QUERY is the query to execute

Alternatively, to submit a query that is read from a file, execute the following (note the use of the _-f_ argument instead of the _-q_ argument used above):

> boot query -b -n $NAMESPACE -l http://$URL:8889 -u $USERNAME -p $PASSWORD -f $QUERY_FILE

where,
* $NAMESPACE is the repository to query, use _kabobhuman_ by default
* $URL is the URL for the machine hosting Blazegraph (the machine running Docker)
* $USERNAME is the Blazegraph username to use (currently _admin_ is the default. An read-only user will be added in the future)
* $PASSWORD is the Blazegraph user password (currently _admin_ is the default. An read-only user will be added in the future)
* $QUERY_FILE is the file containing the query to execute

# Connect to Blazegraph directly using one of its APIs
Blazegraph offers several APIs with which you can connect to Blazegraph directly. Please see the [Blazegraph documentation](https://wiki.blazegraph.com/wiki/index.php/Main_Page) for information on the [REST API](https://wiki.blazegraph.com/wiki/index.php/REST_API) and the [Java Client API](https://wiki.blazegraph.com/wiki/index.php/JAVA_Client_API), among others.

