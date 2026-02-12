# WorkoutStrengthStep Object

## Description
This documentation provides information about the `WorkoutStrengthStep` model, which represents a strength training step within a workout. This step type is only valid when the `eventType` is `crossTraining`.

## Model Properties

| Property          | Type                                                  | Description                                                    |
|-------------------|-------------------------------------------------------|----------------------------------------------------------------|
| type              | [StepType](StepTypeEnum)        | The type of the workout step. This property is always set to `step`. |
| intensity         | [IntensityType](IntensityTypeEnum)  | The intensity level of the workout step.                      |
| duration          | [Duration](DurationModel)                                         | The duration of the workout step.                             |
| target            | [Target](TargetModel)                           | The target of the workout step.                               |
| exerciseName      | string                          | The name of the strength exercise.                            |
| exercisePerSide   | boolean                         | Indicates whether the exercise should be performed per side (e.g., single-leg exercises). |
| order             | number | The order of the workout step within the workout sequence. |

### Example

```json
{
  "type": "step",
  "intensity": "active",
  "duration": {
    "type": "time",
    "value": 1800
  },
  "target": null,  
  "exerciseName": "Single Leg Squat",
  "exercisePerSide": true,
  "order": 1
}
```
