The **Authorized Entities** API endpoint is a streamlined, read-only version of the existing `/permissions` API route. It returns a list of all the organizations, agencies, and advertisers to which a specific `user_id` has access. It does not return any flags/settings associated with the user (e.g., `edit_campaigns`) or with the organization/agency/advertiser (e.g., `dmp_enabled`).

----

## Requesting a List of a User's Authorized Entities (MVP)

    GET $API_BASE/auth.go/v2.0/authorized_entities

**URL-ENCODED PARAMETERS (Required):**
* `adama_token`
* `user_id`

---

**SAMPLE REQUEST:**

```
GET $API_BASE/auth.go/v2.0/authorized_entities?adama_token=162a3f8585875eb7b062b49c8197edcb6818f234&user_id=14180
```

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "data": {
       "organization_id": ["108587"],
       "agency_id": ["20172","38265","63991"],
       "advertiser_id": ["463501","65537","83542","93962"]
  },
  "meta": {
      "status": "success"
  }
}
```

----

## Requesting a Filtered List of a User's Authorized Entities (In Development)

Returns the user's authorized entities, but only for a specific entity type (i.e., organization, agency, or advertiser).

    GET $API_BASE/auth.go/v2.0/authorized_entities

**URL-ENCODED PARAMETERS:**
* `adama_token`
* `user_id`
* `entity_type` (allowed values: `organization`, `agency`, or `advertiser`)

---

**SAMPLE REQUEST:**

```
GET $API_BASE/auth.go/v2.0/authorized_entities?adama_token=162a3f8585875eb7b062b49c8197edcb6818f234
&user_id=26234&entity_type=organization
```

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
  "data": {
       "organization_id": ["43299","19442", "95809"],
  },
  "meta": {
      "status": "success"
  }
}
```