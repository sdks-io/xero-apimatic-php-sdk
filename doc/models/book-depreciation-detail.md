
# Book Depreciation Detail

*This model accepts additional fields of type array.*

## Structure

`BookDepreciationDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currentCapitalGain` | `?float` | Optional | When an asset is disposed, this will be the sell price minus the purchase price if a profit was made. | getCurrentCapitalGain(): ?float | setCurrentCapitalGain(?float currentCapitalGain): void |
| `currentGainLoss` | `?float` | Optional | When an asset is disposed, this will be the lowest one of sell price or purchase price, minus the current book value. | getCurrentGainLoss(): ?float | setCurrentGainLoss(?float currentGainLoss): void |
| `depreciationStartDate` | `?DateTime` | Optional | YYYY-MM-DD | getDepreciationStartDate(): ?\DateTime | setDepreciationStartDate(?\DateTime depreciationStartDate): void |
| `costLimit` | `?float` | Optional | The value of the asset you want to depreciate, if this is less than the cost of the asset. | getCostLimit(): ?float | setCostLimit(?float costLimit): void |
| `residualValue` | `?float` | Optional | The value of the asset remaining when you've fully depreciated it. | getResidualValue(): ?float | setResidualValue(?float residualValue): void |
| `priorAccumDepreciationAmount` | `?float` | Optional | All depreciation prior to the current financial year. | getPriorAccumDepreciationAmount(): ?float | setPriorAccumDepreciationAmount(?float priorAccumDepreciationAmount): void |
| `currentAccumDepreciationAmount` | `?float` | Optional | All depreciation occurring in the current financial year. | getCurrentAccumDepreciationAmount(): ?float | setCurrentAccumDepreciationAmount(?float currentAccumDepreciationAmount): void |
| `businessUseCapitalGain` | `?float` | Optional | (New Zealand Orgs Only) The portion of capital gain realised from the disposal of a fixed asset that is attributable to its business use. | getBusinessUseCapitalGain(): ?float | setBusinessUseCapitalGain(?float businessUseCapitalGain): void |
| `businessUseCurrentGainLoss` | `?float` | Optional | (New Zealand Orgs Only) Represents the gain or loss from the disposal of the business use portion of a fixed asset. This value records the financial result (profit or loss) related specifically to the asset’s business use. | getBusinessUseCurrentGainLoss(): ?float | setBusinessUseCurrentGainLoss(?float businessUseCurrentGainLoss): void |
| `privateUseCapitalGain` | `?float` | Optional | (New Zealand Orgs Only) The portion of capital gain realised from the disposal of a fixed asset that is attributable to its private (non-business) use. | getPrivateUseCapitalGain(): ?float | setPrivateUseCapitalGain(?float privateUseCapitalGain): void |
| `privateUseCurrentGainLoss` | `?float` | Optional | (New Zealand Orgs Only) Represents the gain or loss from the disposal of the private use portion of a fixed asset. This value records the financial result (profit or loss) related specifically to the asset’s private use. | getPrivateUseCurrentGainLoss(): ?float | setPrivateUseCurrentGainLoss(?float privateUseCurrentGainLoss): void |
| `initialDeductionPercentage` | `?float` | Optional | (New Zealand Orgs Only) The Investment Boost deduction percentage. | getInitialDeductionPercentage(): ?float | setInitialDeductionPercentage(?float initialDeductionPercentage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "currentCapitalGain": 5.25,
  "currentGainLoss": 10.5,
  "depreciationStartDate": "07/01/2015 00:00:00",
  "costLimit": 9000.0,
  "residualValue": 10000.0,
  "priorAccumDepreciationAmount": 0.45,
  "currentAccumDepreciationAmount": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

