The **Authorized Entities** API endpoint is a streamlined, read-only version of the existing `/permissions` API route. It returns a list of all the organizations, agencies, and advertisers to which a specific user_id has access. It does not return any flags/settings associated with the user (e.g., edit_campaigns) or with the organization/agency/advertiser (e.g., dmp_enabled).

----

## Getting a List of a User's Authorized Entities

When a role is created, the endpoint returns a GUID used to identify that role in future calls.

    GET $API_BASE/auth.go/v2.0/authorized_entities

**URL-ENCODED PARAMETERS:**
* `adama_token`
* `user_id`

---

**SAMPLE REQUEST:**

`GET $API_BASE/auth.go/v2.0/authorized_entities?adama_token=162a3f8585875eb7b062b49c8197edcb6818f234&user_id=14180`

**Return (Success) Examples based on current code:**
200 OK Response Code
```
{
  "data" : {
       "organization_id": ["108587"],
       "agency_id": ["20172","38265","63991"],
       "advertiser_id": ["463501","65537","83542","93962"]
  },
  "meta" : {
      "status" : "ok"
  }
}
```



=============================

# Response Codes

## Success Codes

**Status Code:**  `200 - OK` 

Standard response for successful HTTP request 

|Status Message | Context |
| ------------- | ------- |
| success | `GET`, `PUT`, `DELETE` |

----
**Status Code:**  `201 - Created`

Successful request, resulting in creation of a resource 

|Status Message | Context |
| ------------- | ------- |
| success | `POST`,  `PUT` |

----

**Sample Success Response:**
`200 - OK`
```
{
  "data" : {
       "organization_id": ["108587"],
       "agency_id": ["20172","38265","63991"],
       "advertiser_id": ["463501","65537","83542","93962"]
  },
  "meta" : {
      "status": "success"
  }
}
```

--------

## Error Codes

**Status Code:**  `400 - Bad Request`

Server can't process request due to client error

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `unknownApi` | API request is not recognized | `POST`, `GET`, `PUT`, `DELETE` |
| `parseError` | request body could not be parsed | `POST`, `PUT`, `DELETE` |
| `invalidParameter` | one or more parameters are invalid | `POST`, `GET`, `PUT`, `DELETE` |
| `missingParameter` | one or more required parameters are missing | `POST`, `GET`, `PUT`, `DELETE` |
| `badRequest` | request is invalid or improperly formatted | `POST`, `GET`, `PUT`, `DELETE` |

----

**Status Code:**  `401 - Unauthorized`

The required authentication credentials were not provided for this request

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `invalidAuthentication` | authentication credentials are not valid for this request | `POST`, `GET`, `PUT`, `DELETE` |
| `missingAuthentication` | authentication credentials were not provided | `POST`, `GET`, `PUT`, `DELETE` |

----
**Status Code:**  `403 - Forbidden`

Valid authorization was not provided for this request

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `unauthorized` | authorization is not valid for this request | `POST`, `GET`, `PUT`, `DELETE` |
| `expiredSession` | session has expired | `POST`, `GET`, `PUT`, `DELETE` |
| `expiredKey` | API key has expired | `POST`, `GET`, `PUT`, `DELETE` |
| `invalidKey` | API key is invalid | `POST`, `GET`, `PUT`, `DELETE` |

----
**Status Code:**  `404 - Not Found`

A requested resource could not be found

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `notFound` | a resource associated with this request could not be found | `POST`, `GET`, `PUT`, `DELETE` |

----
**Status Code:**  `429 - Too Many Requests`

The required authorization was not provided

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `rateLimitExceeded` | too many requests have been made within a given time span | `POST`, `GET`, `PUT`, `DELETE` |

----

**Status Code:**  `500 - Internal Server Error`

Server failed to fulfill a valid request

| Error Code | Error Message | Context |
| ------------- | ----------- | ------- |
| `internalError` | request failed due to an internal error | `POST`, `GET`, `PUT`, `DELETE` |

-----

**Sample Error Response**
`403 - Forbidden`
```
{
    "errors": [
            {
                "code": "expiredKey", 
                "message": "API key has expired"
            }
    ]
    "meta": {
        "status": "error"
}  
```
