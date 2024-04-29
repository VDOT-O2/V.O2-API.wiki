# WorkoutRepeatStep Object

## Description
This documentation provides information about the `WorkoutRepeatStep` model, which represents a repeat step within a workout.

## Model Properties

| Property | Type | Description |
|----------|------|-------------|
| type     | [StepType](StepTypeEnum) | The type of the workout step. This property is always set to `RepeatStep`. |
| repeatValue |  number (nullable) | The repeat step value. |
| steps    | Array of objects of type [WorkoutStep](WorkoutStepModel) or [WorkoutRepeatStep](WorkoutRepeatStepModel) | Collection of workout steps for the event. Each object in array represents a speficic workout step type, indicated by the `type` field. Possible types: [WorkoutStep](WorkoutStepModel) or [WorkoutRepeatStep](WorkoutRepeatStepModel) |
| order    | number | The order of the workout step within the workout sequence. |

### Example

```json
{
  "type": "repeatStep",
  "repeatValue": 4,
  "steps": [
    {
      "type": "step",
      "intensity": "interval",
      "duration": {
        "type": "distance",
        "value": 400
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
        "value": 400
      },
      "target": null,
      "order": 3
    }
  ],
  "order": 4
}
```