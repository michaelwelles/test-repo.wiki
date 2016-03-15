# Response Codes


**Status Code:**  `200 - OK` 

**Status Code Description:** Standard response for successful HTTP request 

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| N/A | Success | `GET`, `PUT`(?), `HEAD`(?),  `DELETE` |

----
**Status Code:**  `201 - Created`

**Status Code Description:** Successful request, resulting in creation of a resource 

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| N/A | Resource created | `POST`,  `PUT`(?) |

----
**Status Code:**  `400 - Bad Request`

**Status Code Description:** Server can't process request due to client error

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unknownApi` | API request is not recognized | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `parseError` | Request body could not be parsed | `POST`, `PUT`(?), `HEAD`(?), `DELETE` |
| `invalidParameter` | One or more required parameters are invalid | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `missingParameter` | One or more required parameters are missing | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `keyExpired` | API key has expired | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `keyInvalid` | API key is invalid | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `badRequest` | Request is invalid or properly formatted | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----
**Status Code:**  `401 - Unauthorized`

**Status Code Description:** The required authentication was not provided

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unauthorized` | You are not authorized to make this request | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
| `sessionExpired` | Session has expired | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |

----
**Status Code:**  `403 - Forbidden`

**Status Code Description:** The required authorization was not provided

| Error Code | Status Message | Context |
| ------------- | ----------- | ------- |
| `unauthorized` | You are not authorized to make this request | `POST`, `GET`, `PUT`(?), `HEAD`(?), `DELETE` |
