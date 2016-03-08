Users can be assigned Context Roles for a specific set of resources. These Context Roles define what 

Context Roles are collections of one or more policies that can be assigned to users for specific resources. An individual user can be assigned multiple roles with each role assignment defining policies for a different set of resources. Roles can include policies across multiple services, as long as those services are all associated with the same user type (e.g., Adama).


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
| `user_type` | which DB user associated with | `adama`, `mashery`, or `onelogin` | yes |

---
**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `201 Created`

    {
        "data": {
            "user_id": "86453",
            "url": "http://authorization/users/86453",
            "uuid": "381d65d8-0d54-4077-a684-8d48933bd65d",
            "username": "joe@mediamath.com",
            "user_type": "adama"
        },
        "meta": {
            "status": "success"
        }
    }
---

## Assigning Context Roles to Users

Once a user has been created, it can be assigned roles and resources.

**REQUEST:**

     POST $API_BASE/authorization/v1.0/users/assignments
 
---
**PARAMETERS:**

Include the following parameters as `application/json` form data for each assignment:

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `user_id` | user's unique id | Int (10) | yes |
| `role_id` | role assigned to user | GUID | yes |
| `resources` | list of resources for that user/role combination | Array of GUIDs | yes |
  
---

    {
        "user_id": "86453",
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


**SAMPLE REQUEST:**   ?? can we do multiple assignations

JSON formatted (`Content-Type: application/json`) POST body parameters:

    "assignments": [
        {
            "user_id": "53982",
            "role_id": "7f63cf4e-dd7b-4134-9c84-938551c715a6",
            "policies": ["urn:changes:policies:68e56b51-dee0-49e3-bae7-c8f7a9d81c22","urn:changes:policies:6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
    }, 


    "errors": [
            {
                "code":"not-found", 
                "message":"adama_token is required"
            }
    ]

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
