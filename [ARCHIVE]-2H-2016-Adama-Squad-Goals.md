## Improve Adama’s Performance and Capacity ([PRODUCT-558](https://issues.mediamath.com/browse/PRODUCT-558))
 
### Deploy Flattened Permisions Table to Production
([INFRA-1152](https://issues.mediamath.com/browse/INFRA-1152), [INFRA-1425](https://issues.mediamath.com/browse/INFRA-1425), [INFRA-1426](https://issues.mediamath.com/browse/INFRA-1426), [INFRA-1625](https://issues.mediamath.com/browse/INFRA-1625))
Denormalize several Adama DB user tables into a highly indexed, flat structure that can be used for high-performance user permissions lookups.
 
### Turn on Connection Caching in Production
([INFRA-1461](https://issues.mediamath.com/browse/INFRA-1461))
Improve Adama DB capacity by caching DB connections.
 
### Turn on Memcached for User Permissions in Production
([INFRA-1462](https://issues.mediamath.com/browse/INFRA-1462))
Activate a memcached caching layer in front of the get_user_permissions_by stored procedure.
 
### Improve Adama Slave Server Utilization for Reads
([INFRA-1360](https://issues.mediamath.com/browse/INFRA-1360))
Identify API routes that only require read access to Adama and redirect those queries to the slave servers to free up master server capacity.
 
### Improve Adama Performance Tracking
([INFRA-1666](https://issues.mediamath.com/browse/INFRA-1666))
Research the best methods and/or plugins for using Kibana to make informative histogram reports that track Adama performance. Develop reports and dashboards and use them to identify areas for future development.
 
### Create Adama Squad SLAs
Develop and document standards for Adama authentication/authorization and Adama Squad service performance.
 
### Fix Poorly-Performing DB Queries
([INFRA-1673](https://issues.mediamath.com/browse/INFRA-1673), [INFRA-1719](https://issues.mediamath.com/browse/INFRA-1719), [INFRA-1769](https://issues.mediamath.com/browse/INFRA-1769))
Update slow, inefficient SQL queries to improve Adama performance.

***

## Start Decomposing Adama
 
### Modularize Deployment of Auth Squad Services
([PRODUCT-555](https://issues.mediamath.com/browse/PRODUCT-555), [INFRA 1467](https://issues.mediamath.com/browse/INFRA-1467), [INFRA-1468](https://issues.mediamath.com/browse/INFRA-1468), [INFRA-1416](https://issues.mediamath.com/browse/INFRA-1416))
Make our services (OAuth, User, Authorization) easily deployable to ECS using Docker and Terraform.
 
### Prepare Authorization Service for Integration with Changes and Plex
([PRODUCT-591](https://issues.mediamath.com/browse/PRODUCT-591))
Get the Authorization Service ready for adoption by the Changes/Plex team. Support their requirements for policy definitions and role assignments.
 
### Prepare Authorization Service for Integration with DMP Team
([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556))
Work with the DMP team so the Authorization Service meets their requirements for delivering access beyond the context of a specific user.
 
### Start Moving User Management Out of Adama
([PRODUCT-574](https://issues.mediamath.com/browse/PRODUCT-574), [INFRA-1417](https://issues.mediamath.com/browse/INFRA-1417), [INFRA-1459](https://issues.mediamath.com/browse/INFRA-1459))
Begin replacing Adama’s management of user data and sessions with standalone services, and migrate parts of the user tables out of Adama and to a dedicated data store.
 
### Update Strand Login Module
([PRODUCT-557](https://issues.mediamath.com/browse/PRODUCT-557))
Update login pages so they use our User, OAuth, and Authorization services instead of Adama for authentication. Implement a uniform login process that can support a variety of authentication protocols (e.g., OAuth and SAML).

### Develop Adama Decomposition Guidelines
([INFRA-1709](https://issues.mediamath.com/browse/INFRA-1709))
Develop, document, and evangelize standards and tools for decomposing Adama into microservices.

***
 
## Enable Continuous Integration / Deployment ([INFRA-1353](https://issues.mediamath.com/browse/INFRA-1353))
Allow developers to automatically deploy to Production whenever they want, so they can make small, incremental improvements that can be more easily tested and rolled back.
 
### Separate T1DB Deploys from Standard Adama Deploys
([INFRA-1683](https://issues.mediamath.com/browse/INFRA-1683)) 
Support continuous integration/deployment for Adama and manage a tighter control on DB changes, by making the deployment process for the T1DB independent from the regular Adama deployment.
 
### Set Up Suite of Python Integration Tests
([INFRA-1684](https://issues.mediamath.com/browse/INFRA-1684), [INFRA-1685](https://issues.mediamath.com/browse/INFRA-1685)) 
Enable the full suite of Python integration tests to run against Master and kick-off these tests with every commit to Master.
 
### Set Up Fully Automated Deploys for Adama
([INFRA-1686](https://issues.mediamath.com/browse/INFRA-1686))
Create the framework for automatically deploying Adama after a commit to the Master branch.


***
 
## Implementation of Disaster Recovery Plan
A fair amount of work has been done in 1H 2016 towards improving and speeding up the stack failover process, so that if the EWR data center goes down, users can be quickly switched over to the T1 API stack running out of the JFK data center. But some work remains to further automate the process and to get the turn-around time well under 3 hours.

### Stack Failover Software Configuration
The hardware needed for a full failover stack is already in place at JFK, but there are a number of software setup and configuration stories (TBD) remaining, along with a ton of testing.