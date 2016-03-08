Users can be assigned roles for a specific set of resources. The roles determine what specific access the user has to those resources.

A user created with the Authorization Service must correspond to an existing user for the service/application (e.g., Adama) associated with the resources the user needs access to.

## Creating a User

When a user is created, the endpoint returns a user_id to identify that user in future calls. The newly created user needs to be associated with an existing user in the DB defined by the user_type parameter.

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
