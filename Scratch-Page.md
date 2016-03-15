# Response Codes

## Success Codes

**Status Code:**  `200 - OK` 

Standard response for successful HTTP request 

|Status Message | Context |
| ------------- | ------- |
| Success | `GET`, `PUT`, `DELETE` |

----
**Status Code:**  `201 - Created`

Successful request, resulting in creation of a resource 

|Status Message | Context |
| ------------- | ------- |
| Success | `POST`,  `PUT` |

----

**Sample Success Response:**

```
{
  "data" : {
       "organization_id": ["108587"],
       "agency_id": ["20172","38265","63991"],
       "advertiser_id": ["463501","65537","83542","93962"]
  },
  "meta" : {
      "status" : "success"
  }
}
```

--------

## Error Codes

**Status Code:**  `400 - Bad Request`

Server can't process request due to client error

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unknownApi` | API request is not recognized | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `parseError` | Request body could not be parsed | `POST`, `PUT`(?), `HEAD`(?), `DELETE` |
| `invalidParameter` | One or more parameters are invalid | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `missingParameter` | One or more required parameters are missing | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `badRequest` | Request is invalid or improperly formatted | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `keyExpired` | API key has expired | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `keyInvalid` | API key is invalid | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----

**Status Code:**  `401 - Unauthorized`

Authentication credentials were not provided

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `authenticationMissing` | Authentication credentials were not provided | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----
**Status Code:**  `403 - Forbidden`

Valid authentication and authorization for this request were not provided

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unauthorized` | You are not authorized to make this request | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `sessionExpired` | Session has expired | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----
**Status Code:**  `404 - Not Found`

A requested resource could not be found

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `notFound` | A resource associated with the request could not be found | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----
**Status Code:**  `429 - Forbidden`

The required authorization was not provided

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unauthorized` | You are not authorized to make this request | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `rateLimitExceeded` | Too many requests have been made within a given time span | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----

**Status Code:**  `500 - Internal Server Error`

Server failed to fulfill a valid request

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `internalError` | Request failed due to an internal error | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

