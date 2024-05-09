# V.O2 REST API - Status codes

V.O2 API uses conventional HTTP response codes to indicate the success or failure of an API request.

HTTP Status code summary

> | http code     | name                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | OK        | Successful response                                |
> | `401`         | Unauthorized                | No valid bearer token provided |
> | `404`         | Not Found         | The requested resource does not exist    |
> | `429`         | Too Many Requests         | User exceeded API limit quota    |
