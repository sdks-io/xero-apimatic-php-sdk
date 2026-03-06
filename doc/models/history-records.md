
# History Records

*This model accepts additional fields of type array.*

## Structure

`HistoryRecords`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `historyRecords` | [`?(HistoryRecord[])`](../../doc/models/history-record.md) | Optional | - | getHistoryRecords(): ?array | setHistoryRecords(?array historyRecords): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "HistoryRecords": [
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

