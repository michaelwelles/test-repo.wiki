Policies are the foundation of the new Authorization Service. A policy defines a set of permissions for one or more resources associated with a specific service. The policies can then be combined into roles that can be assigned to users.


## Creating Policies

When a policy is created, the endpoint returns a GUID used to identify that policy in future calls.

**REQUEST**

     POST $API_BASE/authorization/v1.0/policies

---
**PARAMETERS**

Include the following parameters as `application/x-www-form-urlencoded` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `description` | description of policy | String (max 64 characters) | no |
| `service` | service associated with resources | String (max 64 characters) | yes |
| `resources` | list of entities being accessed  | String (max 64 characters per resource) | yes |
| `access` | user's access to resource | `allow` or `deny` | yes |
| `perms` | permitted operations on resource | any combination of `create`, `read`, `write`, `delete` | yes |
  
---

**SAMPLE REQUESTS**

Sample #1 - URL-encoded POST body parameters

    description="Admin access to Changes and dashboard",
    access="allow",
    service="changes",
    resources=["urn:changes:dashboard:*","urn:changes:os:*"],
    perms=["create","read","write","delete"]

Sample #2 - URL-encoded POST body parameters

    description="Explicit DENY for dashboard create, write, and delete",
    access="deny",
    service="changes",
    resources=["urn:changes:dashboard:*"],
    perms=["create","write","delete"]

Sample #3 - URL-encoded POST body parameters

    description="Read access to Changes",
    access="allow",
    service="changes",
    resources=["urn:changes:os:*"],
    perms=["read"]


**SUCCESS RESPONSE**

HTTP Response: `201 Created`

    {
        "data": {
            "id": "a346db60-bcb6-4b5f-9a9c-0f94f16538c2",
            "url": "http://authorization/policies/a346db60-bcb6-4b5f-9a9c-0f94f16538c2"
        },
        "meta":{
            "status": "success"
        }
    }


## Reading Policies




POST api_base/entities for creation
GET api_base/entities/:id for retrieval (GET requests should have no side effects)
PUT api_base/entities/:id for replace
POST api_base/entities/:id for partial update - not PATCH (avoid application/json-patch)
DELETE api_base/entities/:id to delete a record

