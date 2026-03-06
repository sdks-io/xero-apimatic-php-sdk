
# Reports

*This model accepts additional fields of type array.*

## Structure

`Reports`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reports` | [`?(Report[])`](../../doc/models/report.md) | Optional | - | getReports(): ?array | setReports(?array reports): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Reports": [
    {
      "ReportName": "ReportName8",
      "ReportType": "AgedPayablesByContact",
      "ReportTitle": "ReportTitle8",
      "ReportDate": "ReportDate6",
      "UpdatedDateUTC": "UpdatedDateUTC4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ReportName": "ReportName8",
      "ReportType": "AgedPayablesByContact",
      "ReportTitle": "ReportTitle8",
      "ReportDate": "ReportDate6",
      "UpdatedDateUTC": "UpdatedDateUTC4",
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

