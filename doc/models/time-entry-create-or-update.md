
# Time Entry Create or Update

Find out more here: [https://developer.xero.com/documentation/projects/time](https://developer.xero.com/documentation/projects/time)

*This model accepts additional fields of type array.*

## Structure

`TimeEntryCreateOrUpdate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `userId` | `string` | Required | The xero user identifier of the person logging the time. | getUserId(): string | setUserId(string userId): void |
| `taskId` | `string` | Required | Identifier of the task that time entry is logged against. | getTaskId(): string | setTaskId(string taskId): void |
| `dateUtc` | `DateTime` | Required | Date time entry is logged on. UTC Date Time in ISO-8601 format. | getDateUtc(): \DateTime | setDateUtc(\DateTime dateUtc): void |
| `duration` | `int` | Required | Number of minutes to be logged. Duration is between 1 and 59940 inclusively. | getDuration(): int | setDuration(int duration): void |
| `description` | `?string` | Optional | An optional description of the time entry, will be set to null if not provided during update. | getDescription(): ?string | setDescription(?string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "userId": "00001a06-0000-0000-0000-000000000000",
  "taskId": "000025ce-0000-0000-0000-000000000000",
  "dateUtc": "2016-03-13T12:52:32.123Z",
  "duration": 170,
  "description": "description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

