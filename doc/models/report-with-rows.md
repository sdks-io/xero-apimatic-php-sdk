
# Report With Rows

*This model accepts additional fields of type array.*

## Structure

`ReportWithRows`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reports` | [`?(ReportWithRow[])`](../../doc/models/report-with-row.md) | Optional | - | getReports(): ?array | setReports(?array reports): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Reports": [
    {
      "ReportID": "ReportID2",
      "ReportName": "ReportName8",
      "ReportTitle": "ReportTitle8",
      "ReportType": "ReportType4",
      "ReportTitles": [
        "ReportTitles1",
        "ReportTitles2",
        "ReportTitles3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ReportID": "ReportID2",
      "ReportName": "ReportName8",
      "ReportTitle": "ReportTitle8",
      "ReportType": "ReportType4",
      "ReportTitles": [
        "ReportTitles1",
        "ReportTitles2",
        "ReportTitles3"
      ],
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

