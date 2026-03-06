
# Time Entry

Find out more here: [https://developer.xero.com/documentation/projects/time](https://developer.xero.com/documentation/projects/time)

*This model accepts additional fields of type array.*

## Structure

`TimeEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `timeEntryId` | `?string` | Optional | Identifier of the time entry. | getTimeEntryId(): ?string | setTimeEntryId(?string timeEntryId): void |
| `userId` | `?string` | Optional | The xero user identifier of the person who logged time. | getUserId(): ?string | setUserId(?string userId): void |
| `projectId` | `?string` | Optional | Identifier of the project, that the task (which the time entry is logged against) belongs to. | getProjectId(): ?string | setProjectId(?string projectId): void |
| `taskId` | `?string` | Optional | Identifier of the task that time entry is logged against. | getTaskId(): ?string | setTaskId(?string taskId): void |
| `dateUtc` | `?DateTime` | Optional | The date time that time entry is logged on. UTC Date Time in ISO-8601 format. | getDateUtc(): ?\DateTime | setDateUtc(?\DateTime dateUtc): void |
| `dateEnteredUtc` | `?DateTime` | Optional | The date time that time entry is created. UTC Date Time in ISO-8601 format. By default it is set to server time. | getDateEnteredUtc(): ?\DateTime | setDateEnteredUtc(?\DateTime dateEnteredUtc): void |
| `duration` | `?int` | Optional | The duration of logged minutes. | getDuration(): ?int | setDuration(?int duration): void |
| `description` | `?string` | Optional | A description of the time entry. | getDescription(): ?string | setDescription(?string description): void |
| `status` | [`?string(Status111)`](../../doc/models/status-111.md) | Optional | Status of the time entry. By default a time entry is created with status of `ACTIVE`. A `LOCKED` state indicates that the time entry is currently changing state (for example being invoiced). Updates are not allowed when in this state. It will have a status of INVOICED once it is invoiced. | getStatus(): ?string | setStatus(?string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "timeEntryId": "00001d14-0000-0000-0000-000000000000",
  "userId": "00000582-0000-0000-0000-000000000000",
  "projectId": "000008c0-0000-0000-0000-000000000000",
  "taskId": "0000114a-0000-0000-0000-000000000000",
  "dateUtc": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

