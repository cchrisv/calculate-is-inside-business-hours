# Calculate Is Inside Business Hours

Salesforce Flow invocable action that checks whether a given DateTime falls within the active window of a specified Business Hours record. Holidays are included in the calculation.

## What It Does

This action wraps Salesforce's native `BusinessHours.isWithin()` method and exposes it as a Flow-callable invocable action. Use it to gate time-sensitive logic — for example, only send a notification if the current time is inside support hours, or route a case differently after hours.

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Date | DateTime | Yes | The DateTime to evaluate against the business hours window |
| Business Hours Id | Text | Yes | The Salesforce record ID of the Business Hours to check against |

## Output

| Parameter | Type | Description |
|-----------|------|-------------|
| Is within Business Hours? | Boolean | True if the given DateTime falls inside the specified business hours |

## Installation

Deploy to your Salesforce org using SFDX:

```bash
sf project deploy start --source-dir force-app
```

## Documentation

Full documentation, usage guides, and troubleshooting: [professorflow.com/components/calculate-is-inside-business-hours](https://professorflow.com/components/calculate-is-inside-business-hours)

## License

[MIT](LICENSE)
