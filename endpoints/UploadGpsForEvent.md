## Upload GPS data for specific event

##### Endpoint
 <code>POST</code> <code>/v1/vdot-workouts/upload-gps/{eventId}</code> Upload GPS data for specific {eventId}.

##### Required scope
> write:upload-gps

##### Authorization
> OAuth 2.0 [(documentation)](OAuth)

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | eventId   |  required | string                  | The specific event unique identifier  |

##### Request Parameters (form-data)

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | file       |  required | File                  | Valid GPS file  |
> | uploadId   |  required | string                  | The identifier of the upload  |
> | sourceId   |  optional | string                  | The source identifier  |
> | sourceName |  optional | string                  | The source name        |

##### Response codes

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`        | Successful response                                |
> | `400`         | `application/json`        | Request not sent as `multipart/form-data`, missing `uploadId` or invalid GPS file |
> | `401`         | `application/json`                | Bearer Token not valid or expired |
> | `403`         | `application/json`                | Bearer Token does not include the `write:upload-gps` scope |
> | `404`         | `application/json`         | Event or User not found    |
> | `429`         | `application/json`         | Exceeded API limit quota    |
> | `500`         | `application/json`         | Internal server error    |

Exactly one file must be sent per request.

##### Example cURL request

> ```bash
> curl https://api.vdoto2.com/v1/vdot-workouts/upload-gps/3973bf74-f0e8-4a54-8752-6240694ef447 \
> --header 'Authorization: Bearer your_access_token' \
> --form 'file=@"sample.fit"' \
> --form 'uploadId="my upload id"' \
> --form 'sourceId="my source id"' \
> --form 'sourceName="source name"'
> ```

##### Response Model

Success response

##### Sample response

<details>

```json
{
    "Success": true,
    "Message": "ok"
}

```
</details>
