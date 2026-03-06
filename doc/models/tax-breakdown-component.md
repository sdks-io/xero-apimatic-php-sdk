
# Tax Breakdown Component

*This model accepts additional fields of type array.*

## Structure

`TaxBreakdownComponent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `taxComponentId` | `?string` | Optional | The unique ID number of this component | getTaxComponentId(): ?string | setTaxComponentId(?string taxComponentId): void |
| `type` | [`?string(Type2)`](../../doc/models/type-2.md) | Optional | The type of the jurisdiction | getType(): ?string | setType(?string type): void |
| `name` | `?string` | Optional | The name of the jurisdiction | getName(): ?string | setName(?string name): void |
| `taxPercentage` | `?float` | Optional | The percentage of the tax | getTaxPercentage(): ?float | setTaxPercentage(?float taxPercentage): void |
| `taxAmount` | `?float` | Optional | The amount of the tax | getTaxAmount(): ?float | setTaxAmount(?float taxAmount): void |
| `taxableAmount` | `?float` | Optional | The amount that is taxable | getTaxableAmount(): ?float | setTaxableAmount(?float taxableAmount): void |
| `nonTaxableAmount` | `?float` | Optional | The amount that is not taxable | getNonTaxableAmount(): ?float | setNonTaxableAmount(?float nonTaxableAmount): void |
| `exemptAmount` | `?float` | Optional | The amount that is exempt | getExemptAmount(): ?float | setExemptAmount(?float exemptAmount): void |
| `stateAssignedNo` | `?string` | Optional | The state assigned number of the jurisdiction | getStateAssignedNo(): ?string | setStateAssignedNo(?string stateAssignedNo): void |
| `jurisdictionRegion` | `?string` | Optional | Name identifying the region within the country | getJurisdictionRegion(): ?string | setJurisdictionRegion(?string jurisdictionRegion): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TaxComponentId": "0000125a-0000-0000-0000-000000000000",
  "Type": "SYSGST/USSPECIAL",
  "Name": "Name4",
  "TaxPercentage": 9.06,
  "TaxAmount": 110.86,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

