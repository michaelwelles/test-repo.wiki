Users can be assigned Context Roles for a specific set of resources. These Context Roles define what 

Context Roles are collections of one or more policies that can be assigned to users for specific resources. An individual user can be assigned multiple roles with each role assignment defining policies for a different set of resources. Roles can include policies across multiple services, as long as those services are all associated with the same user type (e.g., Adama).


## Creating a User

When a role is created, the endpoint returns a GUID used to identify that role in future calls.

**REQUEST:**

     POST $API_BASE/authorization/v1.0/users

---
**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `username` | user's unique id | String (max ??? characters) | yes |
| `user_type` | which DB user associated with | `adama`, `mashery`, or `onelogin` | yes |
  
---



## Assigning Context Roles to Users

When a role is created, the endpoint returns a GUID used to identify that role in future calls.

**REQUEST:**

     POST $API_BASE/authorization/v1.0/users

---
**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `role_description` | description of role | String (max 255 characters) | no |
| `policies` | list of policies included in role  | Array of GUIDs | yes |
  
---

**SAMPLE REQUEST:**

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "role_description": "Changes ADMIN",
        "policies": ["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
    }

---
**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `201 Created`

    {
        "data": {
            "role_id": "83be2b7f-bd51-4d59-bca2-6589d5a432cc",
            "url": "http://authorization/policies/83be2b7f-bd51-4d59-bca2-6589d5a432cc"
        },
        "meta": {
            "status": "success"
        }
    }
---

## Reading a Context Role

**REQUEST:**

     GET $API_BASE/authorization/v1.0/roles/:[role_id]

**SAMPLE RESPONSE:**

HTTP Response: `200 OK`

    {
        "data": {
            "role_description": "Changes ADMIN",
            "policies": ["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
        },
        "meta": {
            "status": "success"
        }
    }

---
## Replacing a Role

**REQUEST:**

     PUT $API_BASE/authorization/v1.0/roles/:[role_id]

---
## Updating a Role

**REQUEST:**

     POST $API_BASE/authorization/v1.0/roles/:[role_id]

---
## Deleting a Role

**REQUEST:**

     DELETE $API_BASE/authorization/v1.0/roles/:[role_id]
