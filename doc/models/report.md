
# Report

Find out more here: [http://developer.xero.com/documentation/api/reports/](http://developer.xero.com/documentation/api/reports/)

*This model accepts additional fields of type array.*

## Structure

`Report`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reportName` | `?string` | Optional | See Prepayment Types | getReportName(): ?string | setReportName(?string reportName): void |
| `reportType` | [`?string(ReportType)`](../../doc/models/report-type.md) | Optional | See Prepayment Types | getReportType(): ?string | setReportType(?string reportType): void |
| `reportTitle` | `?string` | Optional | See Prepayment Types | getReportTitle(): ?string | setReportTitle(?string reportTitle): void |
| `reportDate` | `?string` | Optional | Date of report | getReportDate(): ?string | setReportDate(?string reportDate): void |
| `updatedDateUtc` | `?string` | Optional | Updated Date | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `contacts` | [`?(TenNinetyNineContact[])`](../../doc/models/ten-ninety-nine-contact.md) | Optional | - | getContacts(): ?array | setContacts(?array contacts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "ReportName": "ReportName2",
  "ReportType": "AgedPayablesByContact",
  "ReportTitle": "ReportTitle4",
  "ReportDate": "ReportDate2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

