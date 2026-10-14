## Workouts Get By Date Range

##### Endpoint
 <code>GET</code> <code>/v1/vdot-workouts/{fromDate}/{toDate}</code> Find complete workouts based on provided date range.

##### Required scope
> read:workouts

##### Authorization
> OAuth 2.0 [(documentation)](OAuth)

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | fromDate   |  required | string                  | The specific input in Date format (yyyy-MM-dd)  |
> | toDate     |  required | string                  | The specific input in Date format (yyyy-MM-dd) |

##### Limitations
Please note that difference between the from date and to date cannot be greater than 60 days.  \
'To date' has to be greater or equal to 'From date'.


##### Response codes

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`        | Successful response                                |
> | `400`         | `application/json`        | Invalid date range (see Limitations)               |
> | `401`         | `application/json`                | Bearer Token not valid or expired |
> | `403`         | `application/json`                | Bearer Token does not include the `read:workouts` scope |
> | `404`         | `application/json`         | Event or User not found    |
> | `429`         | `application/json`         | Exceeded API limit quota    |

##### Example cURL request

> ```bash
> curl https://api.vdoto2.com/v1/vdot-workouts/2024-01-01/2024-02-25 \
>	-H "Authorization: Bearer your_access_token"
> ```

##### Response Model

An array of VdotWorkout models, see [VdotWorkout](VdotWorkoutModel) object reference for a complete list of properties.

##### Sample response

<details>

```json
[
    {
        "eventId": "daa61499-4eb6-40c6-b89a-8e35cbad1450",
        "eventName": "Easy Run",
        "eventDate": "2024-01-30T00:00:00",
        "eventType": "easyPace",
        "status": "completed",
        "steps": [
            {
                "type": "step",
                "intensity": "interval",
                "duration": {
                    "type": "distance",
                    "value": 3223.0
                },
                "target": {
                    "type": "speed",
                    "value": null,
                    "valueLow": 3.1198868751525879,
                    "valueHigh": 3.4387447834014893
                },
                "order": 0
            }
        ]
    },
    {
        "eventId": "7465e778-3116-4aaf-b309-4ab7472fbffd",
        "eventName": "Easy Run",
        "eventDate": "2024-03-10T00:00:00",
        "eventType": "easyPace",
        "status": "planned",
        "steps": [
            {
                "type": "step",
                "intensity": "interval",
                "duration": {
                    "type": "distance",
                    "value": 9656.0
                },
                "target": {
                    "type": "speed",
                    "value": null,
                    "valueLow": 3.1198868751525879,
                    "valueHigh": 3.4387447834014893
                },
                "order": 0
            }
        ]
    }     
]

```
</details>
