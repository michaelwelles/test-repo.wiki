The Search Service enables complex, full-text search across MediaMath data and is made up of the following components:

* **Changes** - a distributed log service that allows developers to publish entity data and events for consumption by other services
* **Elasticsearch** - a highly scalable open-source, full-text search engine that can store and search big volumes of data quickly and in near realtime (approx. one-second delay).
* **Search Indexer** - reads data from various Changes topics and feeds them into Elasticsearch for indexing and storage

To enable search across specific T1 data fields, that data needs to be published to one or more Changes topics and the Search Indexer needs to be configured to consume those topics and pass the appropriate data to Elasticsearch. Once in Elasticsearch, developers can make sophisticated queries using the Elasticsearch APIs.

There are two basic ways to run searches: one is by sending search parameters through the REST request URI and the other is by sending them through the REST request body. The request body method allows you to be more expressive and also to define your searches in a more readable JSON format.

Documentation on structuring Elasticsearch queries can be found in the [Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search.html).

**Examples:**

The following examples work with the Components Creative search, accessible through http://search-engine.aws.infra.mediamath.com:9200/adamaone/creative/_search, using VPN.

[ Examples to come ]


