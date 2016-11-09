The **Authorized Entities** API endpoint is a streamlined, fast, read-only version of the existing `/permissions` API route. It can return:
* a list of all the organizations, agencies, and advertisers to which a specific `user_id` has a direct or indirect association, as well as that user's `type`, `role`, and `scope`
* a list of all users directly associated with a specific entity

Note: the endpoint doesn't return any flags/settings associated with the user (e.g., `edit_campaigns`) or with the associated organizations, agencies, or advertisers (e.g., `dmp_enabled`).

=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=

## Validating a Token
When given an `access_token` and `access_secret`, this route can validate the token and return the `entity_id` and `entity_id_type` associated with the token.

**REQUEST:**

    POST $API_BASE/ident

**PARAMETERS:**

Include the following parameters as `application/json` form data:
* `access_token`
* `access_secret`

---

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "data": {
       "entity_id": "5",
       "entity_type_id": "8"
  },
  "meta": {
      "status": "ok"
  }
}
```

Note: see [here](https://github.com/MediaMath/entities/blob/master/entities.json) for a list of `entity_type_id` values.


    m.Get("/entitlement", EntitlementGetHandler)
    m.Delete("/entitlement", EntitlementDeleteHandler) //GET params, not POST body payload.
    m.Post("/entitlement", EntitlementPostHandler)


## Entitlements
The `/entitlement` route can be used to assign and retrieve entitlements for subjects (e.g., user, strategies) that are granted specific permissions (e.g., read, create) to objects (e.g., supply sources, pixel bundle).

### Creating an Entitlement

**REQUEST:**

    POST $API_BASE/entitlement

**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `access_token` | Adama access token | String | yes |
| `access_secret` | Adama access secret | String | yes |
| `subject_id` | entity's id number | Integer | yes |
| `subject_type` | type of entity | String | yes |
| `object_id` | entity's id number | Integer | yes |
| `object_type` | type of entity | String | yes |
| `permission_level` | specific access permission | String | yes |

Notes:
* Existing permission levels are: `read`, `edit`, `edit access`, `create`, `create access`, `delete`, `delete access`, `grant_entitlement`, `access to create an entitlement`, `revoke_entitlement`, `access to revoke an entitlement`, and `list`
* Existing entity types can be found [here](https://github.com/MediaMath/entities/blob/master/entities.json).

---

**SAMPLE REQUEST:**

     GET $API_BASE/entitlement?subject_id=:[subject_id]&subject_type_id=:[subject_type_id]&object_id=:[object_id]&object_type_id=:[object_type_id]

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "access_token": "441c8e5a9286f76c9cfd47dab94cd7d1a6edde0f",
        "access_secret": "Admin access to Affiperf campaign logs",
        "subject_id": "Affiperf Campaign Admin",
        "subject_type_id": "Admin access to Affiperf campaign logs",
        "object_id": "changes",
        "object_type_id": ["ewr-t1db-x2-keryxp-4","ewr-t1db-x2-keryxp-5"],
        "access": "allow",
        "permission_level": "read"
    }

---
**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 Created`

    {
        "data": {
            "policy_id": "a346db60-bcb6-4b5f-9a9c-0f94f16538c2",
            "url": "http://api.mediamath.com/authorization/v1.0/policies/a346db60-bcb6-4b5f-9a9c-0f94f16538c2"
        },
        "meta": {
            "status": "success"
        }
    }
---

### Retrieving an Entitlement

**REQUEST:**

     GET $API_BASE/entitlement?subject_id=:[subject_id]&subject_type_id=:[subject_type_id]&object_id=:[object_id]&object_type_id=:[object_type_id]

**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `access_token` | Adama access token | String | yes |
| `access_secret` | Adama access secret | String | yes |
| `subject_id` | entity's id number | Integer | yes |
| `subject_type` | type of entity | String | yes |
| `object_id` | entity's id number | Integer | yes |
| `object_type` | type of entity | String | yes |

**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized?service=changes&subject=62832&resource=2d9011ed-202b-4b55-a468-58253fe8ae6a&perm=read


**SAMPLE RESPONSE:**

HTTP Response: `200 OK`

    {
        "data": {
            "permission_level": ["read","write"]
        },
        "meta": {
            "status": "success"
        }
    }

---


+++++




POST /ident 
	Arguments:
		- access_token (STRING)
		- access_secret (STRING)
	Responses:
		- 200: {"entity_id": INT, "entity_type_id": INT}
		- 401: {"error": "Not found"}


The Authorization Service's `/authorized` endpoint returns `true` if a subject (e.g., a user) has a specific permission for a resource managed by a service.

     GET $API_BASE/authorization/v1.0/authorized?service=[service_id]&subject=[subject_id]&resource=[resource_id]&perm=[perm]

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `service` | service name or id | String (max 255 characters) | yes |
| `subject` | subject seeking access to resource | String (max 255 characters) | yes |
| `resource` | authorized resource | String (max 255 characters) | yes |
| `perm` | specific access permission | String (max 50 characters) | yes |


**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized?service=changes&subject=62832&resource=2d9011ed-202b-4b55-a468-58253fe8ae6a&perm=read

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`

    {
        "authorized": true
    }





----

## API Documentation

```
POST /ident 
	Arguments:
		- access_token (STRING)
		- access_secret (STRING)
	Responses:
		- 200: {"entity_id": INT, "entity_type_id": INT}
		- 401: {"error": "Not found"}

GET /entitlement?subject_id=INT&subject_type_id=INT&object_id=INT&object_type_id=INT
	Responses:
		- 200: {"permission_level": $INTEGER_FLAG}
		- 401: {"error": "Not found"}

GET /entitlement?user_id=INT&object_id=INT&object_type_id=INT
	Responses:
		- 200: {"permission_level": $INTEGER_FLAG}
		- 401: {"error": "Not found"}

GET /expect_entitlement?user_id=INT&object_id=INT&object_type_id=INT&permission_level=FLAG_STRING - expected_flag=INT where INT is 2^x, and if it exists, the response is simply true/false. This should be faster, because we get to break when we've found a single match instead of continuing through.
	RESPONSE:
		- 200: {"entitled": true}
		- 404: {"entitled": false}

POST /entitlement
	Arguments:
		- access_token for auth (STRING)
		- access_secret for auth (STRING)

		- subject_id INT
		- subject_type STRING
		- object_id INT
		- object_type STRING

		- permission_level STRING
		
		
	Responses:
		- 200: {"entity_id": INT, "entity_type_id": INT}
		- 401: {"error": "Not found"}

GET /authorized_entities?user_id=INT&adama_token=STRING
    Arguments:
        - adama_token
        - user_id
        - debug_flag

    Responses:
        - 200: {"advertiser_id":[INT...],"agency_id":[INT...],"organization_id":[INT...]}
        - 400: {"error": "adama_token is required"}
        - 401: {"error": "This T1 Session doesn't exist."}
        - 401: {"error": "T1 session user \"<UserID>\" may not access requested user id \"<UserID>\"."}
        - 404: {"error": "This User doesn't exist."}
        - 500: {"error": "<error description>"}
```


    m.Post("/ident", IdentHandler)

pass in the access token / secret - fields from
authorized token =
authenticate token , associated with entity_id and type -
apps team - a app type

thing that’s trying to make the changes - for Deals we created a service entity type
they would get entity_type Deals Microservice

whatever is trying to make the change

only need to call this if they want to know entity id and type
need to call this so they know what entity id and type
validate that they have a correct token and secret

they could also just try and make a call and see if it gets revoked

    m.Get("/entitlement", EntitlementGetHandler)
    m.Delete("/entitlement", EntitlementDeleteHandler) //GET params, not POST body payload.
    m.Post("/entitlement", EntitlementPostHandler)

11:42
entitlement between two things
subject - thing that is being granted permission
object - things that subject is being given access to

it does know about users and the org tree

subject_type - should be coming from the entity services
define what’s

11:47
Entity service -

/entities

https://github.com/MediaMath/entities/blob/master/entities.json

permission level is the kind of grant write, read - Auth.go

after 3:30 -

    m.Get("/entities", EntitiesGetHandler)

    m.Get("/entitled", EntitledGetHandler)

    m.Get("/authorized_entities", AuthorizedEntitiesGetHandler)
    m.Get("/authorized_entities/(?P<entity_type>(organization|agency|advertiser))/(?P<entity_id>[\\d]+)/users", AuthorizedEntitiesUsersGetHandler)

    m.Get("/healthcheck", HealthcheckGetHandler)

    m.Get("/slowroute", slowRouteHandler)

    m.Post("/v1.0/authorizations/policies", protected, PostAuthorizationPolicies)
    m.Get("/v1.0/authorizations/policies", protected, GetAuthorizationPolicies)
    m.Get("/v1.0/authorizations/policies/:id", protected, GetAuthorizationPolicy)
    m.Delete("/v1.0/authorizations/policies/:id", protected, DeleteAuthorizationPolicy)

    m.Post("/v1.0/authorizations/roles", protected, PostAuthorizationRoles)
    m.Get("/v1.0/authorizations/roles", protected, GetAuthorizationRoles)
    m.Get("/v1.0/authorizations/roles/:id", protected, GetAuthorizationRole)
    m.Delete("/v1.0/authorizations/roles/:id", protected, DeleteAuthorizationRole)

    m.Get("/v1.0/authorizations/subjects/:id", protected, GetAuthorizationUser)
    m.Post("/v1.0/authorizations/subjects", protected, PostAuthorizationUsers)
    m.Put("/v1.0/authorizations/subjects", protected, PutAuthorizationUsers)
    m.Get("/v1.0/authorizations/subjects", protected, GetAuthorizationUsers)

    m.Delete("/v1.0/authorizations/subjects/:id", protected, DeleteAuthorizationUser)
    m.Delete("/v1.0/authorizations/subjects/:userid/roles/:roleid", protected, DeleteAuthorizationUserRole)

    m.Get("/v1.0/authorized", protected, GetAuthorize)

    m.Get("/authorized_entities", AuthorizedEntitiesGetHandler)
    m.Get("/authorized_entities/(?P<entity_type>(organization|agency|advertiser))/(?P<entity_id>[\\d]+)/users", AuthorizedEntitiesUsersGetHandler)




----

### Requesting a List of a User's Authorized Entities

    GET $API_BASE/authorization/v1.0/authorized_entities/

**URL-ENCODED PARAMETERS (Required):**
* `adama_token`
* `user_id`

---

**SAMPLE REQUEST:**

```
GET $API_BASE/authorization/v1.0/authorized_entities/?adama_token=162a3f8585875eb7b062b49c8197edcb6818f234&user_id=14180
```

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "data": {
       "advertiser_id": ["463501","65537","83542","93962"],
       "agency_id": ["20172","38265","63991"],
       "organization_id": ["108587"],
       "role": "MANAGER",
       "scope": "SELECT",
       "type": "AGENCY"
  },
  "meta": {
      "status": "ok"
  }
}
```

**Note:** this route returns all the entities _**directly**_ associated with a user (i.e., existing as entries in the `user_organizations`, `user_agencies`, or `user_advertisers` database tables) as well as any entities _**indirectly**_ associated with that user (e.g., as the parent organization and agency of a directly-associated advertiser). 

---

### Requesting a List of All Users Associated With an Entity

Returns all users directly associated with a specific entity.

    GET $API_BASE/authorization/v1.0/authorized_entities/organization/:[organization_id]/users/

    GET $API_BASE/authorization/v1.0/authorized_entities/agency/:[agency_id]/users/

    GET $API_BASE/authorization/v1.0/authorized_entities/advertiser/:[advertiser_id]/users/

**URL-ENCODED PARAMETERS:**
* `adama_token`

---

**SAMPLE REQUEST:**

```
GET $API_BASE//authorization/v1.0/authorized_entities/agency/38726/users/?adama_token=162a3f8585875eb7b062b49c8197edcb6818f234
```

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "data": {
       "users": ["7564","8329","13972","18364","24912"]
  },
  "meta": {
      "status": "ok"
  }
}
```