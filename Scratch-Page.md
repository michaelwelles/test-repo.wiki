**Response Codes**

| Status Code | Status Code Description | Error Code | Error Message | Context | Causes |
| ----------- | ---------- | ------------- | ----------- | ------- | :-----: |
| `200 - OK` | Standard response for successful HTTP requests | N/A | N/A | `GET`, `PUT`(?), `HEAD`(?), `DELETE` | Successful call |
| `201 - Created` | Request has been fulfilled, resulting in the creation of a new resource | N/A | N/A | `POST`, `PUT`(?) | Creation of new policy, role, or role assignment |
| `400 - Bad Request` | Server can't/won't process request due to a request error | invalidParameter | One or more parameters are invalid | `POST`,  `GET`, `PUT`(?), `HEAD`(?), `DELETE` | Creation of new policy, role, or role assignment |
| `400 - Bad Request` | Server can't/won't process request due to a request error | missingParameter | One or more required parameters are missing | `POST`,  `GET`, `PUT`(?), `HEAD`(?), `DELETE` | Creation of new policy, role, or role assignment |


badRequest
keyExpired
keyInvalid
invalidParameter
unknownApi

https://developers.google.com/doubleclick-search/v2/standard-error-responses#BAD_REQUEST


| `perm` | access permission | String (max 64 characters) | yes |


Not 304 ?

- 200 - OK
- 201 - Created
- 304 - Not Modified
- 400 - Bad Request
- 401 - Unauthorized
- 403 - Forbidden
- 404 – Not Found
- 500 - Internal Server Error




Listed below are some suggested authorization requests. The set of requests are designed to answer the following questions:

* Does a user have a specific permission for a specific resource?
* What permissions does a user have for a specific resource?
* Which resources does a user have a specific permission for?
* What are all the permissions a user has?
* Who are all the users with specific permissions for a specific resource?
* Who are all the users with access to a specific resource?

Additional requests can be included based on customer needs. 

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

**SAMPLE SUCCESS RESPONSE:**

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


**SAMPLE SUCCESS RESPONSE:**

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

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "user_id": "43526",
        "perms": ["read"],
        "resources": ["2d9011ed-202b-4b55-a468-58253fe8ae6a","ddba9d1f-8726-4006-a64a-be49674edf5c"]
    },
    "meta": {
        "status": "success"
    }
}
```

---

### What are all the permissions a user has?

     GET $API_BASE/authorization/v1.0/authorized/:[user_id]

**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized/43526

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "user_id": "43526",
        {
            "resources": "2d9011ed-202b-4b55-a468-58253fe8ae6a",                
            "perms": ["read","write"]
        }
        {
            "resources": "ddba9d1f-8726-4006-a64a-be49674edf5c", 
            "perms": ["read"]           
        }
    },
    "meta": {
        "status": "success"
    }
}
```

---

### Who are all the users with specific permissions for a specific resource?

     GET $API_BASE/authorization/v1.0/authorized?resource=xxx&perm=xxx

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `resource` | authorized resource | GUID | yes |
| `perm` | access permission | String (max 64 characters) | yes |

**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized?resource=2d9011ed-202b-4b55-a468-58253fe8ae6a&perm=read,write

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "resources": ["2d9011ed-202b-4b55-a468-58253fe8ae6a"],
        "perms": ["read","write"],
        "user_ids": ["43526","72943","13329","97832","43526"]
    },
    "meta": {
        "status": "success"
    }
}
```

---

### Who are all the users with access to a specific resource?

     GET $API_BASE/authorization/v1.0/authorized?resource=xxx

**PARAMETERS:**

| Field  | Description | Allowed Values | Required ? |
| ------ | ----------- | -------------- | :--------: |
| `resource` | authorized resource | GUID | yes |

**SAMPLE REQUEST:**

     GET $API_BASE/authorization/v1.0/authorized?resource=14050de1-a445-4dfb-96e9-28efa9f8dc41

**SAMPLE SUCCESS RESPONSE:**

HTTP Response: `200 OK`
```
{
    "data": {
        "resources": "2d9011ed-202b-4b55-a468-58253fe8ae6a",
        {
            "perms": ["write"],              
            "user_id": ["77526","54911","49720"]
        }
        {
            "perms": ["read"],
            "user_id": ["10043","54911"]
        }
    },
    "meta": {
        "status": "success"
    }
}
```
