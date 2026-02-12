# VdotWorkout Object

## Description
This documentation provides information about the `VdotWorkout` model, which represents a workout event with given steps provided. Steps array contains elements that may have different model indicated by the `type` field.



| Property    | Type                             | Description                             |
|-------------|----------------------------------|-----------------------------------------|
| eventId     | string                           | Identifier of the event.                |
| eventName   | string                           | Name of the event.                      |
| eventDate   | string                           | Date and time of the event.             |
| eventType   | [EventType](EventTypeEnum)               | Type of the event.                      |
| eventStatus | [EventStatus](EventStatusTypeEnum)              | Status of the event.                    |
| plannedTime | number                              | Planned time for the workout in seconds. |
| plannedDistance | number                          | Planned distance for the workout in meters. |
| crossTrainingType | [CrossTrainingType](../enums/CrossTrainingTypeEnum) | Type of cross training activity. Only present when `eventType` is Cross Training. |
| crossTrainingEffort | [CrossTrainingEffort](../enums/CrossTrainingEffortEnum) (nullable) | Effort level of cross training activity. Optional field, only present when `eventType` is Cross Training. |
| steps       | Array of objects of type [WorkoutStep](WorkoutStepModel), [WorkoutRepeatStep](WorkoutRepeatStepModel), or [WorkoutStrengthStep](WorkoutStrengthStepModel) | Collection of workout steps for the event. Each object in array represents a speficic workout step type, indicated by the `type` field. Possible types: [WorkoutStep](WorkoutStepModel), [WorkoutRepeatStep](WorkoutRepeatStepModel), or [WorkoutStrengthStep](WorkoutStrengthStepModel) (only valid when `eventType` is `crossTraining`)|

#### Example
<details>  

```json
{
    "eventId": "78edbf80-30ef-40ba-ac93-d8661ebb2b49",
    "eventName": "Quality Session",
    "eventDate": "2024-03-29T00:00:00",
    "eventType": "qualitySession",
    "status": "planned",
    "plannedTime": 3600,
    "plannedDistance": 8000,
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

#### Cross Training Example
<details>  

```json
{
    "eventId": "a5f2c3d1-4567-89ab-cdef-123456789abc",
    "eventName": "Easy Bike Ride",
    "eventDate": "2024-03-30T00:00:00",
    "eventType": "crossTraining",
    "status": "planned",
    "plannedTime": 2400,
    "plannedDistance": 15000,
    "crossTrainingType": "bike",
    "crossTrainingEffort": "easy",
    "steps": []
}

```
</details>

#### Cross Training with Strength Steps Example
<details>  

```json
{
    "eventId": "b6e3d2f4-5678-90bc-def1-234567890def",
    "eventName": "Lower Body Strength",
    "eventDate": "2024-03-31T00:00:00",
    "eventType": "crossTraining",
    "status": "planned",
    "plannedTime": 2700,
    "plannedDistance": 0,
    "crossTrainingType": "strength",
    "crossTrainingEffort": "moderate",
    "steps": [
        {
            "type": "step",
            "exerciseName": "Plank",
            "exercisePerSide": false,
            "intensity": "active",
            "duration": {
                "type": "time",
                "value": 300.0
            },
            "order": 1
        },
        {
            "type": "step",
            "intensity": "recovery",
            "duration": {
                "type": "time",
                "value": 60.0
            },
            "target": null,
            "order": 2
        }
    ]
}
```
</details>
