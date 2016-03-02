Policies are the foundation of the new Authorization Service. A policy defines a set of permissions for one or more resources. The policies can then be combined into roles that can be assigned to users.


## Creating Policies

Upon creation, a policy is assigned a GUID.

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
**SUCCESS RESPONSE**

HTTP Response: `201 Created`

    {
        "data": {
            "id": "[Policy GUID]",
            "url": "http://authorization/policies/[Policy GUID]"
        },
        "meta":{
            "status": "success"
        }
    }

---
**EXAMPLES**  


// Policy #1
Body:
{
    "description": "Read/write/delete orderspace policy",           // equivalent to MANAGER role
    "access": "allow",
    "service": "changes",
    "resources": "urn:changes:os:*",
    "perms": ["read","write","delete"]
}




## Reading Policies

