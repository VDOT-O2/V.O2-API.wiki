## Workout Get By Event ID

##### Endpoint
 <code>GET</code> <code>/v1/vdot-workouts/{eventId}</code> Find complete workout based on provided {eventId}.

##### Required scope
> read:workouts

##### Authorization
> OAuth 2.0 [(documentation)](OAuth)

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | eventId   |  required | string                  | The specific event unique identifier  |


##### Response codes

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`        | Successful response                                |
> | `401`         | `application/json`                | Bearer Token not valid or expired |
> | `403`         | `application/json`                | Bearer Token does not include the `read:workouts` scope |
> | `404`         | `application/json`         | Event or User not found    |
> | `429`         | `application/json`         | Exceeded API limit quota    |

##### Example cURL request

> ```bash
> curl https://api.vdoto2.com/v1/vdot-workouts/06ab5c70-2ec3-401b-8b01-d33a9a4f0a1f \
>	-H "Authorization: Bearer your_access_token"
> ```

##### Response Model

VdotWorkout model, see [VdotWorkout](VdotWorkoutModel) object reference for a complete list of properties.

##### Sample response

<details>

```json
{
    "eventId": "78edbf80-30ef-40ba-ac93-d8661ebb2b49",
    "eventName": "Quality Session",
    "eventDate": "2024-03-29T00:00:00",
    "eventType": "qualitySession",
    "status": "planned",
    "steps": [
        {
            "type": "step",
            "intensity": "warmup",
            "duration": {
                "type": "distance",
                "value": 1609.0
            },
            "target": null,
            "order": 1
        },
        {
            "type": "repeatStep",
            "repeatValue": 4.0,
            "steps": [
                {
                    "type": "step",
                    "intensity": "interval",
                    "duration": {
                        "type": "distance",
                        "value": 400.0
                    },
                    "target": {
                        "type": "speed",
                        "value": null,
                        "valueLow": 4.6121087074279785,
                        "valueHigh": 4.819277286529541
                    },
                    "order": 2
                },
                {
                    "type": "step",
                    "intensity": "recovery",
                    "duration": {
                        "type": "distance",
                        "value": 400.0
                    },
                    "target": null,
                    "order": 3
                }
            ],
            "order": 4
        },
        {
            "type": "repeatStep",
            "repeatValue": 3.0,
            "steps": [
                {
                    "type": "step",
                    "intensity": "interval",
                    "duration": {
                        "type": "distance",
                        "value": 300.0
                    },
                    "target": {
                        "type": "speed",
                        "value": null,
                        "valueLow": 5.1023731231689453,
                        "valueHigh": 5.3571429252624512
                    },
                    "order": 5
                },
                {
                    "type": "step",
                    "intensity": "recovery",
                    "duration": {
                        "type": "distance",
                        "value": 300.0
                    },
                    "target": null,
                    "order": 6
                }
            ],
            "order": 7
        },
        {
            "type": "step",
            "intensity": "cooldown",
            "duration": {
                "type": "distance",
                "value": 1609.0
            },
            "target": null,
            "order": 8
        }
    ]
}

```
</details>
