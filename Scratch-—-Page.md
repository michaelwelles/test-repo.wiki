The **Authorized Entities** API endpoint is a streamlined, fast, read-only version of the existing `/permissions` API route. It can return:
* a list of all the organizations, agencies, and advertisers to which a specific `user_id` has a direct or indirect association, as well as that user's `type`, `role`, and `scope`
* a list of all users directly associated with a specific entity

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
       "type": "AGENCY",
       "role": "MANAGER",
       "scope": "SELECT"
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