Context Roles are collections of one or more policies that can be assigned to users for specific resources. An individual user can be assigned multiple roles with each role assignment defining policies for a different set of resources.


## Creating a Context Role

When a role is created, the endpoint returns a GUID used to identify that role in future calls.

**REQUEST:**

     POST $API_BASE/authorization/v1.0/roles

---
**PARAMETERS:**

Include the following parameters as `application/x-www-form-urlencoded` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `role_description` | description of role | String (max 64 characters) | no |
| `policies` | list of policies included in role  | Array of GUIDs | yes |
  
---

**SAMPLE REQUEST:**

URL-encoded POST body parameters

    role_description="Changes ADMIN",
    policies=["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]

---
**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `201 Created`

    {
        "data": {
            "id": "83be2b7f-bd51-4d59-bca2-6589d5a432cc",
            "url": "http://authorization/policies/83be2b7f-bd51-4d59-bca2-6589d5a432cc"
        },
        "meta":{
            "status": "success"
        }
    }
---

## Reading a Context Role

**REQUEST:**

     PUT $API_BASE/authorization/v1.0/roles:[role id]

**SAMPLE RESPONSE:**

HTTP Response: `200 OK`

    {
        "data": {
            "role_description": "Changes ADMIN",
            "policies": ["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
        },
        "meta":{
            "status": "success"
        }
    }

---
## Replacing a Role

**REQUEST:**

     PUT $API_BASE/authorization/v1.0/roles:[role id]

---
## Updating a Policy

**REQUEST:**

     POST $API_BASE/authorization/v1.0/roles:[role id]

---
## Deleting a Policy

**REQUEST:**

     DELETE $API_BASE/authorization/v1.0/roles:[role id]

