Check out everything awesome we did in only 2 weeks!

## Sprints:

[Auth Squad 2016-20](#auth-squad-2016-20)

[Auth Squad 2016-19](#auth-squad-2016-19)

[Auth Squad 2016-18](#auth-squad-2016-18)

[Auth Squad 2016-17](#auth-squad-2016-17)

[Auth Squad 2016-16](#auth-squad-2016-16)

[Auth Squad 2016-15](#auth-squad-2016-15)

[Auth Squad 2016-14](#auth-squad-2016-14)

[Auth Squad 2016-13](#auth-squad-2016-13)

[Auth Squad 2016-12](#auth-squad-2016-12)

[Auth Squad 2016-11](#auth-squad-2016-11)

[Auth Squad 2016-10](#auth-squad-2016-10)

[Auth Squad 2016-09](#auth-squad-2016-09)

[Auth Squad 2016-08](#auth-squad-2016-08)

[Auth Squad 2016-07](#auth-squad-2016-07)

[Auth Squad 2016-06](#auth-squad-2016-06)

[Auth Squad 2016-05](#auth-squad-2016-05)

[Auth Squad 2016-04](#auth-squad-2016-04)

[Auth Squad 2016-03](#auth-squad-2016-03)

[Auth Sprint 114](#auth-sprint-114)

[Auth Sprint 113](#auth-sprint-113)

[Auth Sprint 112](#auth-sprint-112)

[Auth Sprint 111](#auth-sprint-111)

[Auth Sprint 110](#auth-sprint-110)

[Auth Sprint 109](#auth-sprint-109)

[Auth Sprint 108](#auth-sprint-108)

[Auth Sprint 107](#auth-sprint-107)

[Auth Sprint 106](#auth-sprint-106)

[Auth Sprint 105](#auth-sprint-105)

[Auth Sprint 104](#auth-sprint-104)

[Auth Sprint 103](#auth-sprint-103)

[Auth Sprint 102](#auth-sprint-102)

[Auth Sprint 101](#auth-sprint-101)

[Auth Sprint 100](#auth-sprint-100)

[Auth Sprint 99](#auth-sprint-99)

[Auth Sprint 98](#auth-sprint-98)

[Auth Sprint 97](#auth-sprint-97)

[Auth Sprint 96](#auth-sprint-96)

[Auth Sprint 95](#auth-sprint-95)

[Auth Sprint 94](#auth-sprint-94)

## Auth Squad 2016-20
**September 16th- October 7th**
* Launched user service authentication to internal traffic
* Flat table is 100%


## Auth Squad 2016-19
**September 12-23th**


## Auth Squad 2016-18
**August 19th - September 9th**
* Various Adama performance updates in the works


## Auth Squad 2016-17
**August 15th - August 26th**
* Skip

## Auth Squad 2016-16
**August 1 - August 12**
* User services has it's own data store
* Perl 5.24 coming soon
* Allow app button to Janus

## Auth Squad 2016-15
**July 18 - July 29**
* Vault is available if people want to use it: https://vault.aws.infra.mediamath.com
* Auth.go authorization is now using swagger
* Histograms for latency in Adama

## Auth Squad 2016-14
**July 4 - July 15**

* Auth.go supports read/write connections (Aurora)
* Multiple Scopes supported in Janus/Authorization
* Experimental Vault service running
* JWT supports scopes in the claim information

## Auth Squad 2016-13
**June 20 - July 1**

* Flat Table
* Catalyst Upgrade
* PG Bouncer Deploy
* Whetstone is done
* Login Has Docker Version https://login-elb-docker.aws.infra.mediamath.com/v1.0/healthcheck
* Catch-all Rule for Policies

```
+	adminPolicy, adminPolicyCode := createAuthorization("policies", map[string]interface{}{
+		"access_token":  accessToken,
+		"access_secret": accessSecret,
+		"name":          name,
+		"description":   description,
+		"access":        access,
+		"service":       service,
+		"resource":      "http://www.*",
+		"perms":         perms,
+	})

```

## Auth Squad 2016-12
**June 6 - June 17**
Missed it!

## Auth Squad 2016-11
**May 23 - June 3**

* Auth.go is continuously deployed now
* SAML now associates users with proper organizations
* Experimental branch that flattens user permissions


## Auth Squad 2016-10
**May 9 - May 20**

* Fired company reverse lookup script
* First scoping rule in production for Janus (demo!)
* Auth.go QA4/10


## Auth Squad 2016-09
**April 25 - May 6**

* Janus understands scoping: https://github.com/MediaMath/janus/blob/master/test/test_cases_test.go#L82
* SAML Is Turned on User + Adama
* Session mismatch detection in Adama

## Auth Squad 2016-08
**April 11 - 25**
* Janus is in AWS
* Login issue was isolated
* All services are at go 1.6.2
* New user route in Authorization service

## Auth Squad 2016-07
**March 29 - April 11**
* Connection caching in Adama
* Memcache for user_permissions
* Improved Kibanna logging for Adama
* Code complete improved logout route
* Coming soon improved memcached keys with more randomized seeding.
* Progress in authorization service user + role + service association

## Auth Squad 2016-06
**March 14 - 29**
* JWS is in production
* Auth.go for QA8 is on Amazon
* Performance improvements to Adama.

## Auth Squad 2016-05
**February 29 - March 14**
* Strand 3.0 Login for SAML Integration
* Create roles in authorization service
* Permission Trees are in production
* JWT Token support is baked into Janus now.
* Template::Pure

## Auth Squad 2016-04
**February 16 - 29**
* Janus uses User service
* Integration tests for Janus are significantly faster
* Making some progress on the Authorization routes

## Auth Squad 2016-03
**February 1 - 16**
* Client credentials grant flow added to OAuth2

## Auth Sprint 114

* Nataero in AWS (demo)
* Better diamond grafana graphs
* Tweaks on user service: bug fixes, email suggestion as a parameter.
* Is_saml column was deployed for Adama.

## Auth Sprint 113

* JSON numeric types
* Adama collection improvement in case of 1
* Login service now supports saml authorize callback
* Login is accessible in lower QA envs
* Auth.go supports permission trees
* Open sourced https://github.com/MediaMath/Rose-DBx-Object-MakeMethods-BCrypt
* All go services have been upgraded to 1.5.3

## Auth Sprint 112
* Login service now authenticates/recognizes auth0 accounts

## Auth Sprint 111
* Login Service is now live: https://github.com/MediaMath/login/blob/master/README.md

## Auth Sprint 110
* Login service support LDAP and is behind an SSL ELB
* Prototyped SAML flow in Adama with Auth0
* Documented a potential SAML roadmap: https://github.com/MediaMath/auth.go/blob/master/docs/general/saml_roadmap.md
* Arbac Healthcheck ( https://api.mediamath.com/arbac/healthcheck )

## Auth Sprint 109
* Login Service
* Session Authorization Janus
* Alerting set on entitlements
* Adama Authorization [Research](https://issues.mediamath.com/browse/INFRA-875)
* Fixed JSON bugs and normalized some responses


## Auth Sprint 108

* Login service
* Adama Build in Grim
* Nataero

## Auth Sprint 107

* Janus is in production
* https with entitlements
* working with atlas/packer

## Auth Sprint 106

* BCrypt update: https://github.com/MediaMath/Rose-DBx-Object-MakeMethods-BCrypt
* Auth.go / Janus do hitless deploys
* OAuth is in QA3
* JSON is all finished
* Nataero

## Auth Sprint 105

* OAuth supports refresh token with mashery
* Auth.go + taxonomy launched
* 99% of accounts are bcrypted in production now
* We have a roadmap for Authorization
* We are using CatalystX::OAuth
* Ansible role for Tungsten

## Auth Sprint 104

BYE WEEK

## Auth Sprint 103

  * Demonstrate oauth + mashery
  * JSON v1 is now in open beta.
  * Upgraded Catalyst in production

## Auth Sprint 102

### Key Stories Delivered

  * [INFRA-622](https://issues.mediamath.com/browse/INFRA-622) - Catalyst is upgraded
  * [INFRA-615](https://issues.mediamath.com/browse/INFRA-615) - Bcrypt conversion script
  * Researched mashery accelerator integration.
  * [INFRA-623](https://issues.mediamath.com/browse/INFRA-623) - Auth.go is pulling from artifactory
  * Janus is ansibilized and running http://ewr-vm-d1a.mediamath.com/

## Auth Sprint 101

### Key Stories Delivered

  * [INFRA-541](https://issues.mediamath.com/browse/INFRA-541) - Array Types
  * [INFRA-594](https://issues.mediamath.com/browse/INFRA-594) - JSON/Currency
  * Caduceus in QA
  * New version of Auth.go in production + various bug fixes

## Auth Sprint 100

### Key Stories Delivered
  * [INFRA-549](https://issues.mediamath.com/browse/INFRA-549) - Prototyped an OAuth service + Adama
  * [INFRA-550](https://issues.mediamath.com/browse/INFRA-550) - more 3rd party support for OAuth
  * [INFRA-546](https://issues.mediamath.com/browse/INFRA-546) - Got Adama to the cloud.
  * [INFRA-541](https://issues.mediamath.com/browse/INFRA-541) - Progress on Array types.
  * [INFRA-479](https://issues.mediamath.com/browse/INFRA-479) - DEBUG LOGS!
  * [INFRA-553](https://issues.mediamath.com/browse/INFRA-553) - Auth.go now uses grim
  * Deploying a new version of auth.go for adama taxonomy work

## Auth Sprint 99

### Key Stories Delivered

  * [INFRA-515](https://issues.mediamath.com/browse/INFRA-515) - Prototyped an OAuth service
  * [INFRA-516](https://issues.mediamath.com/browse/INFRA-516), [INFRA-517](https://issues.mediamath.com/browse/INFRA-517),[INFRA-518](https://issues.mediamath.com/browse/INFRA-518),[INFRA-547](https://issues.mediamath.com/browse/INFRA-547),[INFRA-505](https://issues.mediamath.com/browse/INFRA-504) - Caduceus now replicates all tables associated with user_permissions, has a basic integration test, and builds on Grim. 
  * [INFRA-430](https://issues.mediamath.com/browse/INFRA-430), [INFRA-426](https://issues.mediamath.com/browse/INFRA-426), [INFRA-427](https://issues.mediamath.com/browse/INFRA-427),[INFRA-428](https://issues.mediamath.com/browse/INFRA-428),[INFRA-430](https://issues.mediamath.com/browse/INFRA-430),[INFRA-433](https://issues.mediamath.com/browse/INFRA-433),[INFRA-431](https://issues.mediamath.com/browse/INFRA-431),[INFRA-534](https://issues.mediamath.com/browse/INFRA-534) - JSON v2 features for 2.104
  * [INFRA-479](https://issues.mediamath.com/browse/INFRA-479) - DEBUG LOGS!
  * Our squad drove the effort to start a bi-weekly Adama Guild checkin meeting with the express goals of: opening communication lines between squads/tribes and advocating for CD and better deployment processes. The notes can be found [here.](https://github.com/MediaMath/adama/wiki/Adama-Guild-Biweekly-CheckIn)

## Auth Sprint 98

### Key Stories Delivered

  * [INFRA-464](https://issues.mediamath.com/browse/INFRA-464) - Documented an [OAuth roadmap](https://github.com/MediaMath/auth.go/blob/master/docs/general/oauth_roadmap.md)
  * [INFRA-487](https://issues.mediamath.com/browse/INFRA-464) - Versioned our JSON
  * [INFRA-491](https://issues.mediamath.com/browse/INFRA-491) - Jenkins+auth.go+integration tests
  * [INFRA-388](https://issues.mediamath.com/browse/INFRA-388) - Nginx reverse proxy failover!
  * [INFRA-426](https://issues.mediamath.com/browse/INFRA-426) - More JSON support
  * [INFRA-486](https://issues.mediamath.com/browse/INFRA-486) - A better healthcheck route [neat](http://ewr-vm-d1a.mediamath.com/healthcheck)
  * [INFRA-485](https://issues.mediamath.com/browse/INFRA-485) - Now merges now supported in auth.go if tests fail.
  * [INFRA-467](https://issues.mediamath.com/browse/INFRA-467) - Got a ha strategy in place: [haha](https://github.com/MediaMath/auth.go/blob/master/docs/general/ha_roadmap.md)
  * [INFRA-442](https://issues.mediamath.com/browse/INFRA-442) - Created [Caduceus](https://github.com/MediaMath/caduceus), a prototype that listens to keryx stream to keep flat table in sync.

## Auth Sprint 97

### Key Stories Delivered

  * [INFRA-462](https://issues.mediamath.com/browse/INFRA-462) - Auth.go passwords within Ansible are now encrypted
  * [INFRA-442](https://issues.mediamath.com/browse/INFRA-442) - Created [Caduceus](https://github.com/MediaMath/caduceus), a prototype that listens to keryx stream to keep flat table in sync.
  * [INFRA-7](https://issues.mediamath.com/browse/INFRA-7) - Got a openstack box running that makes integration tests run.
  * [INFRA-388](https://issues.mediamath.com/browse/INFRA-388) - We have Nginx running on our QA sandbox nodes as a reverse proxy to auth.go
  * [INFRA-425](https://issues.mediamath.com/browse/INFRA-425) - JSON porting, added a "meta" field to the output. 
  * [INFRA-426](https://issues.mediamath.com/browse/INFRA-426) - JSON porting, creating a "data" field to the output.
  * [INFRA-467](https://issues.mediamath.com/browse/INFRA-467) - Developed a strategy for how we want to setup mysql replication and how we can put that in place with minimal downtime. 

## Auth Sprint 96

### Key Stories Delivered

  * [INFRA-416](https://issues.mediamath.com/browse/INFRA-416) - Logging verbosity in production. (2.101.0)
  * [INFRA-403](https://issues.mediamath.com/browse/INFRA-403) - 0.0.3 Auth.go in production
    - See nice grafana graphs:https://grafana.mediamath.com/#/dashboard/db/auth-squad
    - Works with PAA, now we can deploy with a single command line.

  * [INFRA-444](https://issues.mediamath.com/browse/INFRA-444) - JAAS Module for MathClarity
     - https://github.com/MediaMath/mathclarity-jaas/
     - Uses Adama login endpoint and thus bcrypt'd login

  * [INFRA-424](https://issues.mediamath.com/browse/INFRA-424) - Plumbing for JSON support (2.101.0)
     - Big refactor

  * [INFRA-442](https://issues.mediamath.com/browse/INFRA-442) - Flattened user_permissions procedure output.(2.101.0)
     - Speeds up some of our slower queries in Adama.
     - Still need to work with Jaime to get this in production to test.

  * Service Specs for both [Auth.go](https://github.com/MediaMath/auth.go/blob/master/docs/general/service-spec.md) and [Arbac](https://github.com/MediaMath/arbac/blob/master/service-spec.md).
## Auth Sprint 95

### Key Stories Delivered

 * Deployed bcrypt checking in Adama 2.99.2 with over 10% accounts bcrypted (Jon)
 * Deployed Arbac 0.004 to production.
 * Deployed auth.go 0.0.2 to QA env - still working out PAA to make sure we do this right in production
 * Create a fix to stop large IN statements on pixelbundles route (2.101 release)
 * More PAA work on auth.go
 * Open source, new routing types in Catalyst (Jon)

## Auth Sprint 94
### Kasey 

* Getting auth.go integration tests fully integrated
* PAA

### David

* Started down the road of getting auth.go instrumentation in place for statsd!
* Test coverage report and improved test coverage.

### John

* Deploying bcrypt to prod!


### Logan

* Drafted SLA/Roadmap
* Ability to deploy paa to auth.go static boxes

### Other worthy mentions

* We have a potential release candidate 0.0.2 of the auth.go service

### Next Sprint

**Theme: ** - Deploy auth.go 0.0.2, Arbac 0.004! And bcrypt all user accounts in Adama