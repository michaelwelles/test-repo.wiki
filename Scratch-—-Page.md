Auth Squad Roadmap - 2H 2016 DRAFT

------

| Technical Goal | Est. Start | Est. End | Done |
| ------------- |:-------------:|:-----:|:-----:|
| **Authorization Service** ([INFRA-1010](https://issues.mediamath.com/browse/INFRA-1010))|
| - Make Auth.go More Modular/Scalable ([PRODUCT-555](https://issues.mediamath.com/browse/PRODUCT-555)) | Q2 | Q3 | |
| - Add Scoping to Access Token ([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556)) | Q2 | Q3 | |
| - Research Using Entity Service for Adama DB Access ([INFRA-1457](https://issues.mediamath.com/browse/INFRA-1457)) | Q3 | Q3 | |
| - Roll Out to DMP Team ([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556)) | Q3 | Q4 | |
| - Develop Best Practices for Future Roll-Outs ([INFRA-1456](https://issues.mediamath.com/browse/INFRA-1456)) | Q3 | Q4 | |
| | | | |
| **OAuth 2.0 Service** ([INFRA-501](https://issues.mediamath.com/browse/INFRA-501))|
| - Move Nemo to OAuth Service ([PRODUCT-564](https://issues.mediamath.com/browse/PRODUCT-564)) | Q3 | Q3 | |
| - Research Moving Adama to OAuth Service ([INFRA-1458](https://issues.mediamath.com/browse/INFRA-1458)) | Q3 | Q3 | |
| - Move Adama to OAuth Service - Phase 1 (TBD) | Q4 | Q4 | |
| | | | |
| **User Service** |
| - Replace Adama's /login route with User Service ([INFRA-1417](https://issues.mediamath.com/browse/INFRA-1417)) | Q1 | Q3 | |
| - Research Moving User Data Management from Adama to User Service ([INFRA-1459](https://issues.mediamath.com/browse/INFRA-1459)) | Q3 | Q3 | |
| - Move Adama User Data Management to User Service - Phase 1 (TBD) | Q4 | Q4 | |
| | | | |
| **Strand Login Module** |
| - Take Over Management of T1 Login Pages ([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556)) | Q3 | Q3 | |
| - Update OAuth Credentials Grant/Revoke Screens ([PRODUCT-564](https://issues.mediamath.com/browse/PRODUCT-564)) | Q3 | Q4 | |
| - Add Support for SAML + OAuth 2.0 ([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556)) | Q3 | Q4 | |
| - Add Additional Security Requirements ([PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-556)) | Q3 | Q4 | |
| | | | |
| **Adama Capacity, Performance, Latency** ([PRODUCT-558](https://issues.mediamath.com/browse/PRODUCT-558)) |
| - Deploy Flattened Permissions Table to Production ([INFRA-1426](https://issues.mediamath.com/browse/INFRA-1426)) | Q2 | Q3 | |
| - Turn on Connection Pooling in Production ([INFRA-1460](https://issues.mediamath.com/browse/INFRA-1460)) | Q3 | Q3 | |
| - Turn on Connection Caching in Production ([INFRA-1461](https://issues.mediamath.com/browse/INFRA-1461)) | Q3 | Q3 | |
| - Turn on Memcached for User Permissions in Production ([INFRA-1462](https://issues.mediamath.com/browse/INFRA-1462))  | Q3 | Q3 | |
| - Improve Adama Slave Server Utilization for Reads ([INFRA-1360](https://issues.mediamath.com/browse/INFRA-1360)) | Q3 | Q3 | |
| - Use GraphQL to Improve Search and Queries ([INFRA-1464](https://issues.mediamath.com/browse/INFRA-1464)) | Q4 | Q4 | |
| | | | |
| **Adama Continuous Integration/Deployment**  ([INFRA-1353](https://issues.mediamath.com/browse/INFRA-1353)) |
| - Turn on Jenkins Integration Tests (TBD) | Q3 | Q3 | |
| - Publish Integration Test Best Practices (TBD) | Q3 | Q3 | |
| - Fully Automate Adama Deployment (TBD) | Q3 | Q4 | |
| | | | |
| **Adama Decomposition** ([INFRA-1371](INFRA-1371)) |
| - Publish Micro-Service Best Practices for Decomposing (TBD) | Q3 | Q4 | |

### Table of Contents

- [Authorization Service](#authorization-service-aka-authgo)
- [OAuth 2.0 Service](#oauth-20-service-aka-janus)
- [User Service](#user-service)
- [Nataero](#nataero)
- [Adama JSON Interface](#adama-json-interface)
- [System Improvements](#system-improvements) 
- [Skunk Works](#skunk-works)

<hr>

##### Authorization Service (a.k.a. Auth.go)

We are building a new Policy-Based Authorization service that will allow developers to set up their own authorization model by creating policies and roles that define a user's authorization relationship to service resources.

###### Product Roadmap Epics

* [PRODUCT-160][PRODUCT-160]: Expanded Authentication and Authorization Capabilities - Parent Ticket  
Assignee: Michael Welles

###### JIRA Epics

* [INFRA-1010][INFRA-1010]: New Policy-Based Authorization Service  
Assignee: Michael Welles

###### Feature Set

* Policies define a set of permissions for a service's resources
* Context Roles are collections of policies
* Users can be assigned roles that define their level of authorization for specific resources
* Service includes API calls for creating policies, roles, groups, and user assignments and for querying policy information
* Authorization rules are included in Access Tokens

###### Adoption Goals

* Roll this out, in parallel with the The OAuth 2.0 Service, to Changes and DMP Team
* Develop template for future roll-outs

###### References

* http://www.cs.utexas.edu/~wcook/Drafts/2003/PolicyBasedAuth2003.pdf
* https://github.com/ory-am/ladon
* http://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
* https://github.com/MediaMath/auth.go/wiki/Authorization-Service-Documentation
<hr>

##### OAuth 2.0 Service (a.k.a. Janus)

For 2H 2016, the plan is to make incremental changes to the existing OAuth service and investigate how to move Adama authentication over to OAuth.

###### Product Roadmap Alignment

* [PRODUCT-162][PRODUCT-162]: Third Party Authorizations (OAuth 2.0) via API  
Assignee: Kathryn Chen
* [PRODUCT-160][PRODUCT-160]: Expanded Authentication and Authorization Capabilities - Parent Ticket  
Assignee: Michael Welles

###### JIRA Epic

* [INFRA-501][INFRA-501]: OAuth Build Out  
Assignee: Wil Schobeiri

###### Feature Set

* OAuth 2.0 authorization framework that enables third party applications/services to access user-specific protected resources without storing the user’s username and password
* Micro-service written in Go
* Includes support for scoping via the Authorization Service

###### References

* https://github.com/MediaMath/janus
* https://developer.mediamath.com/docs/read/terminalone_api_overview/Authentication#oauth2-authentication
* https://api.slack.com/docs/oauth-scopes

<hr>

##### User Service (a.k.a. Login Service)

A service that takes over authentication and basic user management from Adama.

###### Product Roadmap Alignment

* [PRODUCT-160][PRODUCT-160]: Expanded Authentication and Authorization Capabilities - Parent Ticket  
Assignee: Michael Welles

###### JIRA Epic

* [INFRA-1371][INFRA-1371]: Adama - Modularization / Decomposition 
Assignee: Michael Welles

###### Feature Set

* Micro-service written in Go
* User authentication
* Basic user management

###### Adoption Goals

* Adama will use this service for /login route in Adama
* Supports OAuth 2.0 and SAML authentication
* Non-Adama services will use this service instead of Adama to authenticate users and validate session cookies

###### References

* https://github.com/MediaMath/login

<hr>

##### Strand Login Module

The Adama Squad will take over the front-end code responsible for the Login-related pages in T1

###### Product Roadmap Alignment

* (TBD)

###### JIRA Epic

* (TBD)

###### Feature Set

* Will support for SAML and OAuth 2.0
* May include additional security requirements (e.g., lock-out)

###### Adoption Goals

* Login pages will support all authentication uses cases

###### References

* (TBD)

<hr>

##### Adama Capacity, Performance, Latency

Updates to improve Adama's performance and reliability

###### Product Roadmap Alignment

* [PRODUCT-469][PRODUCT-469]: 2016 Q2 Adama Stability & Performance Improvements

###### JIRA Epics

* (TBD)

###### Updates

* Deploy user_permissions stored procedure
* Put back a memcached caching layer in front of the get_user_permissions_by stored procedure
* Use DBIx::Connector for connection caching
* Dockerize services for easy deployment on AWS
* Document SLAs for Authorization, OAuth 2.0, and User services

###### Adoption Goals

* Roll out to Adama by EOY 2016

###### References

* (TBD)

<hr>

##### Adama Continuous Integration/Deployment

Allows developers to deploy to Production whenever they want, so they can make small, incremental improvements that can be easily rolled back instead of complex releases.    automated integration testing

###### Product Roadmap Alignment

* (TBD)

###### JIRA Epic

* [INFRA-1371][INFRA-1371]: Adama - Modularization / Decomposition 
Assignee: Michael Welles

###### Feature Set

* Micro-service written in Go
* User authentication
* Basic user management

###### Adoption Goals

* Adama will use this service for /login route in Adama
* Supports OAuth 2.0 and SAML authentication
* Non-Adama services will use this service instead of Adama to authenticate users and validate session cookies

###### References

* https://github.com/MediaMath/login

<hr>

##### Nataero

Nataero is a fast query service. A lightweight, high-speed, read-only version of Adama.

###### Product Roadmap Alignment

* [PRODUCT-252][PRODUCT-252]: Entity Aggregation and Query Service  
Assignee: Roland Crosby

###### JIRA Epic

* [INFRA-822](https://issues.mediamath.com/browse/INFRA-822): New Entity Query Functionality  
Assignee: Roland Crosby

###### Feature Set

* Support expressive query documents
* Provide metadata for discoverability of queryable objects and properties
* Eventually, integrate with an entity aggregation service (like Falcor, Relay/GraphQL, etc.) to allow users to query and join entities across MediaMath APIs/services

###### Adoption Goals

* Deployed to production
* Integrated with user/authorization services

<hr>


##### System Improvements

* Finish the SLA for authorization, OAuth 2.0, and user service
* Create a lighter weight user_permissions stored procedure
* Put back a memcache caching layer in front of the get_user_permissions_by stored procedure
* Use DBIx::Connector for connection caching
* Dockerize/or strategize hybrid data center/aws env for services.
* Enable all services to be deployed via Terraform and be hitless
* Every service will be 100% continuously deployed.

<hr>

##### Skunk Works

This is a list of ideas and services that are just initial thoughts an improvements

* Authorization Proxy Service
* JWT Token Generation
* Open source Postgres OSIN driver

[PRODUCT-152]: https://issues.mediamath.com/browse/PRODUCT-152
[PRODUCT-160]: https://issues.mediamath.com/browse/PRODUCT-160
[PRODUCT-162]: https://issues.mediamath.com/browse/PRODUCT-162
[PRODUCT-182]: https://issues.mediamath.com/browse/PRODUCT-182
[PRODUCT-252]: https://issues.mediamath.com/browse/PRODUCT-252
[INFRA-501]: https://issues.mediamath.com/browse/INFRA-501
[INFRA-513]: https://issues.mediamath.com/browse/INFRA-513
[INFRA-874]: https://issues.mediamath.com/browse/INFRA-874
[INFRA-1010]: https://issues.mediamath.com/browse/INFRA-1010

| | | | |
| **Nataero** - Fully Functioning in QA | Q1 | Q1 | Q1 |
| **Nataero** - Authorization Service Integration | Q1 | Q2 | |
| **Nataero** - Deployed to Production | Q2 | Q2 | |