
# Book Depreciation Setting

*This model accepts additional fields of type array.*

## Structure

`BookDepreciationSetting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `depreciationMethod` | [`?string(DepreciationMethod)`](../../doc/models/depreciation-method.md) | Optional | The method of depreciation applied to this asset. See Depreciation Methods | getDepreciationMethod(): ?string | setDepreciationMethod(?string depreciationMethod): void |
| `averagingMethod` | [`?string(AveragingMethod)`](../../doc/models/averaging-method.md) | Optional | The method of averaging applied to this asset. See Averaging Methods | getAveragingMethod(): ?string | setAveragingMethod(?string averagingMethod): void |
| `depreciationRate` | `?float` | Optional | The rate of depreciation (e.g. 0.05) | getDepreciationRate(): ?float | setDepreciationRate(?float depreciationRate): void |
| `effectiveLifeYears` | `?int` | Optional | Effective life of the asset in years (e.g. 5) | getEffectiveLifeYears(): ?int | setEffectiveLifeYears(?int effectiveLifeYears): void |
| `depreciationCalculationMethod` | [`?string(DepreciationCalculationMethod)`](../../doc/models/depreciation-calculation-method.md) | Optional | See Depreciation Calculation Methods | getDepreciationCalculationMethod(): ?string | setDepreciationCalculationMethod(?string depreciationCalculationMethod): void |
| `depreciableObjectId` | `?string` | Optional | Unique Xero identifier for the depreciable object | getDepreciableObjectId(): ?string | setDepreciableObjectId(?string depreciableObjectId): void |
| `depreciableObjectType` | `?string` | Optional | The type of asset object | getDepreciableObjectType(): ?string | setDepreciableObjectType(?string depreciableObjectType): void |
| `bookEffectiveDateOfChangeId` | `?string` | Optional | Unique Xero identifier for the effective date change | getBookEffectiveDateOfChangeId(): ?string | setBookEffectiveDateOfChangeId(?string bookEffectiveDateOfChangeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "depreciationMethod": "StraightLine",
  "averagingMethod": "ActualDays",
  "depreciationRate": 0.05,
  "effectiveLifeYears": 5,
  "depreciationCalculationMethod": "None",
  "depreciableObjectId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
  "depreciableObjectType": "Asset",
  "bookEffectiveDateOfChangeId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

