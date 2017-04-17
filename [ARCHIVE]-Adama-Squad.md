* Deployment & Provisioning Automation
* Performance
* Centralized logging (accessible by all who need them, eg. Data Platform)
* JSON in/out
* Query layer (regards to with/limit)
* Bulk Access
* Performance focus (Latency, Throughput, and SLAs)
* Cacheing
* Other modernizations
* PG Upgrade
* Perl upgrades
* ORM revisitation
* Apache upgrade/swap
* Big Hairy Stuff:
  * Supervised decomposition
  * Global Distribution
  * DR & HA (JFK failover)
* Finish v1 shutdown
* Define QA requirements/automated regression testing process/etc for contributions to Adama

Priorities listed in kickoff email:

* Migration to the new, consistent direct-hw environment
  * session collision code (in production)
  * more random memcache seeding (in production)
* Completion of SOC2 Compliance efforts
  * something to do with FreeIPA
* Completion of stack failover efforts (targeting a higher level of uptime than the previously named 3-hour outage window)
* Capacity Improvement & Planning
  * story to actually do load testing
  * performance improvements: finish flattened permission table story, finish memcached user-permmissions story, investigate why permissions route is slow for global admins looking up global admins

* Implementation of CI & CD methodologies and other operational excellence initiatives, focusing especially on reducing the friction of contributing to Adama
  * turn on current integration tests for each build
  * make a target in the make file to run integration tests
* Latency Reduction
  * determine where we will measure latency
* Modularization/Decomposition
  * fully integrate user service. 
  * feature release login route calling user service
  * have this turned on for just internal users


JIRA master ticket for 2016 Q2 stability work currently in process: [PRODUCT-469](https://issues.mediamath.com/browse/PRODUCT-469)
