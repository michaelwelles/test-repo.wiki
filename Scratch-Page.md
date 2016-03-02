Policies are the foundation of the new Authorization Service. A policy defines a set of permissions for one or more resources. The policies can then be combined into roles that can be assigned to users.


# Creating Policies


**REQUEST**

     POST $API_BASE/authorization/v1.0/policies


| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `description` | description of policy | String (max 64 characters) | no |
| `service` | service associated with resources | String (max 64 characters) | yes |
| `resources` | list of entities being accessed  | String (max 64 characters per resource) | yes |
| `access` | user's access to resource | `allow` or `deny` | yes |
| `perms` | permitted operations on resource | any combination of `create`, `read`, `write`, `delete` | yes |



POST $API_BASE/authorization/v1.0/policies

// Policy #1
Body:
{
    "description": "Read/write/delete orderspace policy",           // equivalent to MANAGER role
    "access": "allow",
    "service": "changes",
    "resources": "urn:changes:os:*",
    "perms": ["read","write","delete"]
}

Response: 201

{
    "id": "59e6b527-6371-4b19-b373-cda0ba523b7e",
    "url": "http://authorization/policies/59e6b527-6371-4b19-b373-cda0ba523b7e"
}