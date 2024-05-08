## Upload GPS data for specific event

##### Endpoint
 <code>POST</code> <code>/api/v1/vdot-workouts/upload-gps/{eventId}</code> Upload GPS data for specific {eventId}.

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

##### Request body

Valid GPS file (sent as form-data)

##### Response codes

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`        | Successful response                                |
> | `401`         | `application/json`                | Bearer Token not valid or expired |
> | `404`         | `application/json`         | Event or User not found    |
> | `429`         | `application/json`         | Exceeded API limit quota    |
> | `500`         | `application/json`         | Internal server error    |

##### Example cURL request

> ```javascript
> curl --location 'https://vdoto2.com/api/v1/vdot-workouts/upload-gps/3973bf74-f0e8-4a54-8752-6240694ef447?uploadId=sampleupload' \
> --header 'Authorization: Bearer your_bearer_token' \
> --form 'file=@"/C:/files/sample.fit"' \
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
