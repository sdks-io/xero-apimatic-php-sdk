
# Asset Type

*This model accepts additional fields of type array.*

## Structure

`AssetType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assetTypeId` | `?string` | Optional | Xero generated unique identifier for asset types | getAssetTypeId(): ?string | setAssetTypeId(?string assetTypeId): void |
| `assetTypeName` | `string` | Required | The name of the asset type | getAssetTypeName(): string | setAssetTypeName(string assetTypeName): void |
| `fixedAssetAccountId` | `?string` | Optional | The asset account for fixed assets of this type | getFixedAssetAccountId(): ?string | setFixedAssetAccountId(?string fixedAssetAccountId): void |
| `depreciationExpenseAccountId` | `?string` | Optional | The expense account for the depreciation of fixed assets of this type | getDepreciationExpenseAccountId(): ?string | setDepreciationExpenseAccountId(?string depreciationExpenseAccountId): void |
| `accumulatedDepreciationAccountId` | `?string` | Optional | The account for accumulated depreciation of fixed assets of this type | getAccumulatedDepreciationAccountId(): ?string | setAccumulatedDepreciationAccountId(?string accumulatedDepreciationAccountId): void |
| `bookDepreciationSetting` | [`BookDepreciationSetting`](../../doc/models/book-depreciation-setting.md) | Required | - | getBookDepreciationSetting(): BookDepreciationSetting | setBookDepreciationSetting(BookDepreciationSetting bookDepreciationSetting): void |
| `locks` | `?int` | Optional | All asset types that have accumulated depreciation for any assets that use them are deemed ‘locked’ and cannot be removed. | getLocks(): ?int | setLocks(?int locks): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "assetTypeId": "5da209c5-5e19-4a43-b925-71b776c49ced",
  "assetTypeName": "Computer Equipment",
  "fixedAssetAccountId": "24e260f1-bfc4-4766-ad7f-8a8ce01de879",
  "depreciationExpenseAccountId": "b23fc79b-d66b-44b0-a240-e138e086fcbc",
  "accumulatedDepreciationAccountId": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "bookDepreciationSetting": {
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
  },
  "locks": 33,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

