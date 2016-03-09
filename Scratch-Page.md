**Authorization Requests**

below are the 

Does a user have a specific permission for a specific resource (or set of resources)?
What access does a user have for a specific resource?
What users are associated with a given resource?
What all are the resources a user has access to?

There are a number of different responses to this 

---
### Does a user have a specific permission for a specific resource?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]?resource=xxx&perm=xxx

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `resource` | authorized resource | GUID | yes |
| `perm` | access permission | String (max 64 characters) | yes |


**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized/43526?resource=2d9011ed-202b-4b55-a468-58253fe8ae6a&perm=read

**SUCCESS RESPONSE:**

HTTP Response: `200 OK`

    {
        "authorized": true
    }

---

### What permissions does a user have for a specific resource?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]?resource=xxx

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `resource` | authorized resource | GUID | yes |

**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized/43526?resource=2d9011ed-202b-4b55-a468-58253fe8ae6a


**SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "user_id": "43526",
        "resources": ["2d9011ed-202b-4b55-a468-58253fe8ae6a"],                
        "perms": ["read","write"]
    },
    "meta": {
        "status": "success"
    }
}
```
---

### Which resources does a user have a specific permission for?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]?perm=xxx

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `perm` | access permission | String (max 64 characters) | yes |


**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized/43526?perm=read

**SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "user_id": "43526",
        "resources": ["2d9011ed-202b-4b55-a468-58253fe8ae6a","ddba9d1f-8726-4006-a64a-be49674edf5c"],                
        "perms": ["read"]
    },
    "meta": {
        "status": "success"
    }
}
```

---

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]?resource=xxx

**Which resources does a user have a specific permission for?**

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]?perm=xxx

What are all the permissions the user has?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]

Who are all the users with specific permissions for a specific resource?

     GET $API_BASE/authorization/v1.0/authorized?resource=xxx&perm=xxx

Who are all the users with access to a specific resource?

     GET $API_BASE/authorization/v1.0/authorized?resource=xxx





Role assignments already covered

---
**REQUEST:**

Does a user have the given permissions for the listed resource(s)?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]

---
**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `resource` | which service/application DB a user associated with | GUID | yes |
| `perm` | access permission | String (max 64 characters) | yes |

---
**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized/43526?resource=2d9011ed-202b-4b55-a468-58253fe8ae6a&perm=read
---

**SUCCESS RESPONSE:**

HTTP Response: `200 OK`

    {
        "authorized": true
    }

---


     GET $API_BASE/authorization/v1.0/authorized?user_id=xxx&resource=xxx&perm=xxx

// What roles and permissions does a user have for the all the resources associated with that user?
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
**REQUEST:**

     POST $API_BASE/authorization/v1.0/users

---
**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `username` | user's unique id in the associated DB | String (max 64 characters) | yes |
| `user_type` | which service/application DB a user associated with | `adama`, `mashery`, or `onelogin` | yes |

---

**SAMPLE REQUEST:**

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "username": "joe@mediamath.com",
        "user_type": "adama"
    }
---

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `201 Created`

    {
        "data": {
            "user_id": "86453",
            "url": "http://authorization/users/86453",
            "username": "joe@mediamath.com",
            "user_type": "adama",
            "assignments": [ ],
            "creator_id": "28135",
            "created_on": "2016-03-05T10:17:47",
            "updated_on": "2016-03-08T21:20:58"
        },
        "meta": {
            "status": "success"
        }
    }
---
## Reading User Information

**REQUEST:**

     GET $API_BASE/authorization/v1.0/users/:[role_id]

---
## Updating User Information

**REQUEST:**

     POST $API_BASE/authorization/v1.0/users/:[role_id]

---
## Deleting a User

**REQUEST:**

     DELETE $API_BASE/authorization/v1.0/users/:[role_id]

---

## Assigning Context Roles to Users

Once a user has been created, it can be assigned roles and resources.

**REQUEST:**

     POST $API_BASE/authorization/v1.0/users/:[user_id]/assignments
 
---
**PARAMETERS:**

Include the following parameters as `application/json` form data:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `role_id` | role assigned to user | GUID | yes |
| `resources` | list of resources for that user/role combination | Array of Strings | yes |
  
---

**SAMPLE REQUEST:** 

     POST $API_BASE/authorization/v1.0/users/86453/assignments
JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "assignments": [
            {
                "role_id": "6aa65f6f-fe49-492c-842a-32534166932d"
                "resources": ["urn:changes:dashboard:admin",urn:changes:os:34526,urn:changes:os:17545]
            },
            {
                "role_id": "c8f6490b-fb77-47c8-8441-5f6c99b80834"
                "resources": ["urn:changes:os:36254","urn:changes:os:92385"]
            }
        ]
    }

---
**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`

    {
        "data": {
            "user_id": "86453",
            "url": "http://authorization/users/86453",
            "username": "joe@mediamath.com",
            "user_type": "adama",
            "assignments": [
                {
                    "role_id": "6aa65f6f-fe49-492c-842a-32534166932d"
                    "resources": ["urn:changes:dashboard:admin",urn:changes:os:34526,urn:changes:os:17545]
                },
                {
                    "role_id": "c8f6490b-fb77-47c8-8441-5f6c99b80834"
                   "resources": ["urn:changes:os:36254","urn:changes:os:92385"]
                }
            ],
            "creator_id": "28135",
            "created_on": "2016-03-05T10:17:47",
            "updated_on": "2016-03-08T21:27:05"
        },
        "meta": {
            "status": "success"
        }
    }

Note: Updating a user's role assignments will overwrite any existing assignment assigned to that user.

---