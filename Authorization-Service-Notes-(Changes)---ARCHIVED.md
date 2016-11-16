Below are some notes for how the new Authorization Service could get applied to Changes.

## Changes Requirements (MVP):
* Only administrators can create/delete an orderspace, manage who has access to it, and set their permissions
* Administrator actions are not accessable through APIs
* The access level for an individual user/service is determined on a per-orderspace basis
* For an existing orderspace, an individual user/service can have one of the following levels of access:
  * Editor access - read and write
  * Reader access - read-only
  * No access


## Changes Requirements (Long-Term):
* Any user can create a new orderspace, manage who has access to it, and set their permissions
* The access level for an individual user/service is determined by Admins or Managers on a per-orderspace basis
* For an existing orderspace, an individual user/service can have one of the following levels of access:
  * Manager access, includes ability to:
    * Manage access of other users/services
    * Read and write
    * Delete
    * Archive
  * Editor access - read and write
  * Reader access - read-only
  * No access
* Admins have automatic, Manager-level access to all orderspaces as they are created
* Admins may have access to additional features TBD (e.g., deleting users, deauthorizing services)

## Overview

* Policies are access rules attached to resources
* Context roles are a collection of policies
* Users get mapped to context roles for specific resource

## Context Roles

| Context Roles | Read | Write | Delete | Can Assign Users/Services and Roles to Orderspaces | Gets MANAGER Access to All New Orderspaces |
| ------------- | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| ADMIN | X | X | X | X | X |
| MANAGER | X | X | X | X |   |
| EDITOR (MVP) | X | X |   |   |   |
| READER (MVP) | X |   |   |   |   |


## Some Code Samples:

**Defining Policies**

```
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

// Policy #2
Body:
{
    "description": "Dashboard access",           // Dashboard access for admins
    "access": "allow",
    "service": "changes",
    "resources": "urn:changes:dashboard:*",
    "perms": ["create","read","write","delete"]
}

Response: 201

{
    "id": "08acd304-9227-4d72-8af9-7283312ec1d1",
    "url": "http://authorization/policies/08acd304-9227-4d72-8af9-7283312ec1d1"
}

// Policy #3
Body:
{
    "description": "Read/write orderspace policy",           // equivalent to EDITOR role
    "access": "allow",
    "service": "changes",
    "resources": "urn:changes:os:*",
    "perms": ["read","write"]
}

Response: 201

{
    "id": "68e56b51-dee0-49e3-bae7-c8f7a9d81c22",
    "url": "http://authorization/policies/68e56b51-dee0-49e3-bae7-c8f7a9d81c22"
}

// Policy #4
Body:
{
    "description": "Read orderspace policy",               // equivalent to READER role
    "access": "allow",
    "service": "changes",
    "resources": "urn:changes:os:*",
    "perms": "read"
}

Response: 201

{
    "id": "4dc7329d-f931-402b-b98f-93032339f847",
    "url": "http://authorization/policies/4dc7329d-f931-402b-b98f-93032339f847"
}

// Policy #5
Body:
{
    "description": "Permissions for archived resource",           // prevents writing to archived resource
    "access": "deny",
    "service": "changes",
    "resources": "urn:changes:os:*",
    "perms": "write",
    "conditions": ["resource.archived": "true"]
}

Response: 201

{
    "id": "6c8d5f4e-aca2-4175-82d2-fcc90b98f659",
    "url": "http://authorization/policies/6c8d5f4e-aca2-4175-82d2-fcc90b98f659"
}
```

**Defining Context Roles**

```
// Assigning policies to role
POST $API_BASE/authorization/v1.0/roles

{
    "role_description": "ADMIN",                             // Policies #1, #2, and #5
    "policy": ["urn:changes:policies:08acd304-9227-4d72-8af9-7283312ec1d1","urn:changes:policies:59e6b527-6371-4b19-b373-cda0ba523b7e","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
}
{
    "role_description": "MANAGER",                             // Policies #1 and #5
    "policy": ["urn:changes:policies:59e6b527-6371-4b19-b373-cda0ba523b7e","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
}
{
    "role_description": "EDITOR",                             // Policies #3 and #5
    "policy": ["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
}
{
    "role_description": "READER",                             // Policy #4
    "policy": "urn:changes:policies:4dc7329d-f931-402b-b98f-93032339f847"
}
```
Note: these APIs return a GUID that uniquely identifies the defined role. An alternative would be to make the alphanumeric role name unique by adding the service name in front (e.g., CHANGES_ADMIN).

**Assigning Roles**

```
// Assigning roles to user and the resources those roles are associated with
POST $API_BASE/authorization/v1.0/users

{
    "user": "urn:to_client_:client_id1234",
    "resources": "urn:changes:*",
    "role": "b1c62d34-a530-46ca-8336-6571913b7f95"         // ADMIN
}
{
    "user": "urn:to_client_:client_id3546",
    "resources": ["urn:changes:os:1234", "urn:changes:os:5678:*","urn:changes:os:9898"],
    "role": "5f185c65-18b7-4d18-aa33-8769fa0cf911"         // MANAGER
}
{
    "user": "urn:to_client_:client_id8326",
    "resources": ["urn:changes:os:7272", "urn:changes:os:23898"],
    "role": "057f6ec5-c5de-449e-9337-d157545f61d4"         // EDITOR
}
{
    "user": "urn:to_client_:client_id5590",
    "resources": "urn:changes:os:8521",
    "role": "629146a1-f0d1-4998-8cff-000e6a452b7d"         // READER
}
```

**Authorization Requests**

```
// Does a user have the given permissions for the listed resource(s)?
GET $API_BASE/authorization/v1.0/authorized?user=xxx&resource=xxx&perm=xxx

Response: 200

{
    "authorized": true
}
```

```
// What roles and permissions does a user have for the all the resources assocated with that user?
GET $API_BASE/authorization/v1.0/users/[user]

Response: 200

{
   "data": [
     {
       "resource": ["urn:changes:os:7272"],
       "role": "057f6ec5-c5de-449e-9337-d157545f61d4",    // Should this be included?
       "role_description": "EDITOR",                      // Should this be included?
       "perms": ["read","write"]
     }
     {
       "resource": ["urn:changes:os:39865"],
       "role": "629146a1-f0d1-4998-8cff-000e6a452b7d",
       "role_description": "READER",
       "perms": ["read"]
     }
   ]
}
```

```
// What role and permissions does a user have for a specific resource (or set of resources)?
GET $API_BASE/authorization/v1.0/users/[user]?resource=xxx

Response: 200

{
   "data": {
      "resource": ["urn:changes:os:9204"],
      "role": "057f6ec5-c5de-449e-9337-d157545f61d4",    // Should this be included?
      "perms": ["read","write"]
   }
}
```

**Other Requests**

```
// What users are associated with a given resource?
GET $API_BASE/authorization/v1.0/resources/[resource]

Response: 200

{
   "data": [
     {
       "role": "057f6ec5-c5de-449e-9337-d157545f61d4",
       "user: ["urn:to_client_:client_id3665","urn:to_client_:client_id4539","urn:to_client_:client_id8734"],
       "role_description": "EDITOR",                      // Should this be included?
       "perms": ["read","write"]                          // Should this be included?
     }
     {
       "role": "629146a1-f0d1-4998-8cff-000e6a452b7d",
       "user: ["urn:to_client_:client_id5908","urn:to_client_:client_id8203"],
       "role_description": "READER",
       "perms": ["read"]
     }
   ]
}
```

```
// Returns policy definition
GET $API_BASE/authorization/v1.0/policies/[policy]
```

```
// Returns role definition
GET $API_BASE/authorization/v1.0/roles/[role]
```