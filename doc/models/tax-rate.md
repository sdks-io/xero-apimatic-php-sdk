
# Tax Rate

Find out more here: [http://developer.xero.com/documentation/api/tax-rates/](http://developer.xero.com/documentation/api/tax-rates/)

*This model accepts additional fields of type array.*

## Structure

`TaxRate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Name of tax rate | getName(): ?string | setName(?string name): void |
| `taxType` | `?string` | Optional | The tax type | getTaxType(): ?string | setTaxType(?string taxType): void |
| `taxComponents` | [`?(TaxComponent[])`](../../doc/models/tax-component.md) | Optional | See TaxComponents | getTaxComponents(): ?array | setTaxComponents(?array taxComponents): void |
| `status` | [`?string(Status19)`](../../doc/models/status-19.md) | Optional | See Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `reportTaxType` | [`?string(ReportTaxType)`](../../doc/models/report-tax-type.md) | Optional | See ReportTaxTypes | getReportTaxType(): ?string | setReportTaxType(?string reportTaxType): void |
| `canApplyToAssets` | `?bool` | Optional | Boolean to describe if tax rate can be used for asset accounts i.e.  true,false | getCanApplyToAssets(): ?bool | setCanApplyToAssets(?bool canApplyToAssets): void |
| `canApplyToEquity` | `?bool` | Optional | Boolean to describe if tax rate can be used for equity accounts i.e true,false | getCanApplyToEquity(): ?bool | setCanApplyToEquity(?bool canApplyToEquity): void |
| `canApplyToExpenses` | `?bool` | Optional | Boolean to describe if tax rate can be used for expense accounts  i.e. true,false | getCanApplyToExpenses(): ?bool | setCanApplyToExpenses(?bool canApplyToExpenses): void |
| `canApplyToLiabilities` | `?bool` | Optional | Boolean to describe if tax rate can be used for liability accounts  i.e. true,false | getCanApplyToLiabilities(): ?bool | setCanApplyToLiabilities(?bool canApplyToLiabilities): void |
| `canApplyToRevenue` | `?bool` | Optional | Boolean to describe if tax rate can be used for revenue accounts i.e. true,false | getCanApplyToRevenue(): ?bool | setCanApplyToRevenue(?bool canApplyToRevenue): void |
| `displayTaxRate` | `?float` | Optional | Tax Rate (decimal to 4dp) e.g 12.5000 | getDisplayTaxRate(): ?float | setDisplayTaxRate(?float displayTaxRate): void |
| `effectiveRate` | `?float` | Optional | Effective Tax Rate (decimal to 4dp) e.g 12.5000 | getEffectiveRate(): ?float | setEffectiveRate(?float effectiveRate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Name": "Name4",
  "TaxType": "TaxType8",
  "TaxComponents": [
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "Status": "ACTIVE",
  "ReportTaxType": "SROVRLVG",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

