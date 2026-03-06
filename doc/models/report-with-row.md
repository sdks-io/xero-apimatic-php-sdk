
# Report With Row

Find out more here: [http://developer.xero.com/documentation/api/reports/](http://developer.xero.com/documentation/api/reports/)

*This model accepts additional fields of type array.*

## Structure

`ReportWithRow`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reportId` | `?string` | Optional | ID of the Report | getReportId(): ?string | setReportId(?string reportId): void |
| `reportName` | `?string` | Optional | Name of the report | getReportName(): ?string | setReportName(?string reportName): void |
| `reportTitle` | `?string` | Optional | Title of the report | getReportTitle(): ?string | setReportTitle(?string reportTitle): void |
| `reportType` | `?string` | Optional | The type of report (BalanceSheet,ProfitLoss, etc) | getReportType(): ?string | setReportType(?string reportType): void |
| `reportTitles` | `?(string[])` | Optional | Report titles array (3 to 4 strings with the report name, orgnisation name and time frame of report) | getReportTitles(): ?array | setReportTitles(?array reportTitles): void |
| `reportDate` | `?string` | Optional | Date of report | getReportDate(): ?string | setReportDate(?string reportDate): void |
| `rows` | [`?(ReportRows[])`](../../doc/models/report-rows.md) | Optional | - | getRows(): ?array | setRows(?array rows): void |
| `updatedDateUtc` | `?string` | Optional | Updated Date | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `fields` | [`?(ReportFields[])`](../../doc/models/report-fields.md) | Optional | - | getFields(): ?array | setFields(?array fields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "ReportID": "ReportID8",
  "ReportName": "ReportName8",
  "ReportTitle": "ReportTitle4",
  "ReportType": "ReportType0",
  "ReportTitles": [
    "ReportTitles7",
    "ReportTitles8",
    "ReportTitles9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

