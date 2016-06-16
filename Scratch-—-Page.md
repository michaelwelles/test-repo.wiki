Auth Squad Roadmap - 2H 2016

Listed below are the epics and stories that represent the Adama Squad's roadmap for the second half of 2016.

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
| - Publish Integration Testing Best Practices (TBD) | Q3 | Q3 | |
| - Fully Automate Adama Deployment (TBD) | Q3 | Q3 | |
| | | | |
| **Adama Decomposition** ([INFRA-1371](INFRA-1371)) |
| - Publish Micro-Service Best Practices for Decomposing (TBD) | Q3 | Q4 | |

### Table of Contents

- [Authorization Service](#authorization-service-aka-authgo)
- [OAuth 2.0 Service](#oauth-20-service-aka-janus)
- [User Service](#user-service-aka-login-service)
- [Strand Login Module](#strand-login-module)
- [Adama Capacity, Performance, and Latency](#adama-capacity-performance-latency) 
- [Adama Continuous Integration/Deployment](#adama-continuous-integrationdeployment)

<hr>

##### Authorization Service (a.k.a. Auth.go)

We are building a new Policy-Based Authorization service that will allow developers to set up their own authorization model by creating policies and roles that define a user's authorization relationship to service resources.

###### Product Roadmap Epics

* [PRODUCT-555](https://issues.mediamath.com/browse/PRODUCT-555): Authorization Service - Modularize and Make Deployable on AWS  
Assignee: Michael Welles

* [PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-555): Authorization Service - Roll-Out to DMP Team  
Assignee: Michael Welles

###### IPS JIRA Epic

* [INFRA-1010](https://issues.mediamath.com/browse/INFRA-1010): New Policy-Based Authorization Service  
Assignee: Michael Welles

###### Feature Set

* Policies define a set of permissions for a service's resources
* Context Roles are collections of policies
* Users can be assigned roles that define their level of authorization for specific resources
* Service includes API calls for creating policies, roles, groups, and user assignments and for querying policy information
* Authorization rules are included in Access Tokens

###### Adoption Goals

* Roll this out, in parallel with the the OAuth Service, to Changes and DMP Team
* Develop template for future roll-outs

###### References

* http://www.cs.utexas.edu/~wcook/Drafts/2003/PolicyBasedAuth2003.pdf
* https://github.com/ory-am/ladon
* http://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
* https://github.com/MediaMath/auth.go/wiki/Authorization-Service-Documentation
<hr>

##### OAuth 2.0 Service (a.k.a. Janus)

For 2H 2016, the plan is to make incremental changes to the existing OAuth Service, integrate with the Nemo Service, and investigate how to move Adama authentication over to OAuth.

###### Product Roadmap Epics

* [PRODUCT-564](https://issues.mediamath.com/browse/PRODUCT-564): Enable Nemo to use OAuth Service for authentication  
Assignee: Michael Welles

###### IPS JIRA Epic

* [INFRA-501](https://issues.mediamath.com/browse/INFRA-501): OAuth Build Out  
Assignee: Michael Welles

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

###### Product Roadmap Epics

* None

###### IPS JIRA Epic

* [INFRA-1371](https://issues.mediamath.com/browse/INFRA-1371): Adama - Modularization / Decomposition 
Assignee: Michael Welles

###### Feature Set

* Micro-service written in Go
* Provide user authentication and basic user management

###### Adoption Goals

* Adama will use this service for /login route in Adama
* Supports OAuth 2.0 and SAML authentication
* Non-Adama services will use this service instead of Adama to authenticate users and validate session cookies

###### References

* https://github.com/MediaMath/login

<hr>

##### Strand Login Module

The Adama Squad will take over the front-end code responsible for the Login-related pages in T1

###### Product Roadmap Epics

* [PRODUCT-556](https://issues.mediamath.com/browse/PRODUCT-555): Authorization Service - Roll-Out to DMP Team  
Assignee: Michael Welles

###### IPS JIRA Epic

* None

###### Feature Set

* Will support SAML and OAuth 2.0 use cases
* May include additional security requirements (e.g., lock-out)

###### Adoption Goals

* Login pages will support all authentication uses cases

<hr>

##### Adama Capacity, Performance, and Latency

Updates to improve Adama's performance and reliability

###### Product Roadmap Alignment

* [PRODUCT-558](https://issues.mediamath.com/browse/PRODUCT-558): 2016 Q3 Adama Stability & Performance Improvements
Assignee: Michael Welles

###### IPS JIRA Epic

* [INFRA-1352](https://issues.mediamath.com/browse/INFRA-1352): Adama Capacity, Stability, and Performance Improvements
Assignee: Michael Welles


<hr>

##### Adama Continuous Integration/Deployment

Allows developers to deploy to Production whenever they want, so they can make small, incremental improvements that can be more easily tested and rolled back.

###### Product Roadmap Epic

* (TBD)

###### IPS JIRA Epic

* [INFRA-1353](https://issues.mediamath.com/browse/INFRA-1353): Adama - Continuous Integration and Deployment
Assignee: Michael Welles

