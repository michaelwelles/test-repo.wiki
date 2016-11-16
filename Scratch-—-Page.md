The Authorization Service, a.k.a. Auth.go, is a standalone, MediaMath-internal microservice for providing various authorization/permissions/entitlements data for internal MediaMath clients. In addition to returning existing Adama user permissions, the Authorization Service can be used to define and manage custom entitlements and policy-based authorization rules.

[Authorized Entities](#authorized-entities)
[Entitlements](#entitlements)
[Entitlements Access Token Validation](#entitlements-access-token-validation)

---

## Authorized Entities
The **Authorized Entities** API endpoint is a streamlined, fast, read-only version of the existing `/permissions` API route. It can return:
* a list of all the organizations, agencies, and advertisers to which a specific `user_id` has an association, as well as that user's `type`, `role`, and `scope`
* a list of all users _**directly**_ associated with a specific entity (i.e., organization, agency, or advertiser)
* for GLOBAL users, a list of all organizations, agencies, and advertisers (unlike the `/permissions` route which just returns an empty response) 

Note: the endpoint doesn't return any flags/settings associated with the user (e.g., `edit_campaigns`) or with the associated organizations, agencies, or advertisers (e.g., `dmp_enabled`).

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

**Note:** this route returns all the entities _**directly**_ associated with a user (i.e., existing as entries in the `user_organizations`, `user_agencies`, or `user_advertisers` database tables) as well as any entities _**indirectly**_ associated with that user (e.g., a parent agency of a directly-associated advertiser). 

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
---

## Entitlements
The `/entitlement` route can be used to assign and retrieve entitlements for subjects (e.g., user, strategies) that are granted specific permissions (e.g., read, create) to objects (e.g., supply sources, pixel bundle).

### Creating an Entitlement

**REQUEST:**

    POST $API_BASE/entitlement

**PARAMETERS:**

Include the following parameters as `URL-Encoded` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `access_token` | access token | String | yes |
| `access_secret` | access secret | String | yes |
| `subject_id` | entity's id number | Integer | yes |
| `subject_type` | type of entity | String | yes |
| `object_id` | entity's id number | Integer | yes |
| `object_type` | type of entity | String | yes |
| `permission_level` | specific access permission | String | yes |

**SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "success": true
}
```

Notes:
* The entity associated with the access token/secret must have the appropriate `grant_entitlement` permission for the `object_id` in order to grant an entitlement to it.
* Existing permission levels are: `read`, `edit`, `create`, `delete`, `grant_entitlement`, `revoke_entitlement`, and `list`
* To set a number of permission levels (e.g., read, edit, delete) for a single subject/object pair, a separate call for each level is required.
* Existing entity types can be found [here](https://github.com/MediaMath/entities/blob/master/entities.json).
* The owner of this entitlement is set to the entity associated with the access token/secret.
* To get set up with an access token/secret, contact the Adama/Auth Squad.

---

### Retrieving an Entitlement
Entitlements to a specific object can be retrieved for the adama_token owner, a subject, or an individual user using one of the requests below.

**REQUESTS:**

     GET $API_BASE/entitlement?adama_token=:[adama_token]&object_id=:[object_id]&object_type=:[object_type]

     GET $API_BASE/entitlement?subject_id=:[subject_id]&subject_type=:[subject_type]&object_id=:[object_id]&object_type=:[object_type]

     GET $API_BASE/entitlement?user_id=:[user_id]&object_id=:[object_id]&object_type=:[object_type]

**URL-ENCODED PARAMETERS (Required):**

* `adama_token` OR (`subject_id` AND `subject_type`) OR `user_id`
* `object_id`
* `object_type`

**SAMPLE REQUEST:**

     GET $API_BASE/entitlement?adama_token=cf27aa9ee8c61838723197e4e73570a89de1aa6d&subject_type=user&object_id=13&object_type=app

     GET $API_BASE/entitlement?subject_id=17263&subject_type=user&object_id=13&object_type=app

     GET $API_BASE/entitlement?user_id=26171user&object_id=15827&object_type=pixel_bundle

**SAMPLE RESPONSE:**

HTTP Response: `200 OK`

    {
        "permission_flags": ["read","write"]
    }

---

### Deleting an Entitlement

**REQUESTS:**

     DELETE $API_BASE/entitlement?access_token=:[access_token]&access_secret=:[access_secret]&object_id=:[object_id]&object_type=:[object_type]&subject_id=:[subject_id]&subject_type=:[subject_type]&permission_level=:[permission_level]

**URL-ENCODED PARAMETERS (Required):**

* `access_token`
* `access_secret`
* `object_id`
* `object_type`
* `subject_id`
* `subject_type`
* `permission_level`

**SAMPLE REQUEST:**

     DELETE $API_BASE/entitlement?&access_token=J516hPdL92mxr74&&access_secret=FEMFlx5aOuGtbvi8cnEV&object_id=13&object_type=app&subject_id=7263&subject_type=user&&permission_level=read

**SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "success": true
}
```
---

## Entitlements Access Token Validation

### Validating a Token
When given an entitlements `access_token` and `access_secret`, this route can validate the token and return the `entity_id` and `entity_type_id` associated with the token.

**REQUEST:**

    POST $API_BASE/ident

**PARAMETERS:**

Include the following parameters as `URL-Encoded` form data:
* `access_token`
* `access_secret`

---

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "entity_id": "13718",
  "entity_type_id": "1"
}
```


---

## xxxxxxx Authorized xxxxxxx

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
