
# History Record

Find out more here: [https://developer.xero.com/documentation/api/history-and-notes](https://developer.xero.com/documentation/api/history-and-notes)

*This model accepts additional fields of type array.*

## Structure

`HistoryRecord`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `details` | `?string` | Optional | details | getDetails(): ?string | setDetails(?string details): void |
| `changes` | `?string` | Optional | Name of branding theme | getChanges(): ?string | setChanges(?string changes): void |
| `user` | `?string` | Optional | has a value of 0 | getUser(): ?string | setUser(?string user): void |
| `dateUtc` | `?string` | Optional | UTC timestamp of creation date of branding theme | getDateUtc(): ?string | setDateUtc(?string dateUtc): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "DateUTC": "11/14/2019 18:10:38",
  "Details": "Details2",
  "Changes": "Changes8",
  "User": "User0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

