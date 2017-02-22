The Search Service provides access to Elasticsearch.

Can access Elasticsearch directly



2 components:

Search Indexer - reads from Changes topics and feeds Elasticsearch indexer
Elasticsearch - a highly scalable open-source full-text search engine that can store and search big volumes of data quickly and in near real time.
Search Pr

Elasticsearch is a highly scalable open-source full-text search and analytics engine. It allows you to store, search, and analyze big volumes of data quickly and in near real time. It is generally used as the underlying engine/technology that powers applications that have complex search features and requirements.


Basic Concepts:

Near Realtime (NRT)
Elasticsearch is a near real time search platform. What this means is there is a slight latency (normally one second) from the time you index a document until the time it becomes searchable.


There are two basic ways to run searches: one is by sending search parameters through the REST request URI and the other by sending them through the REST request body. The request body method allows you to be more expressive and also to define your searches in a more readable JSON format. 

Questions for kevin

Cluster, nodes, shards

Replication - back up ?


http://search.aws.infra.mediamath.com:9200/adama/_search


