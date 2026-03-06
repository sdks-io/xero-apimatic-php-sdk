
# Asset

*This model accepts additional fields of type array.*

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assetId` | `?string` | Optional | The Xero-generated Id for the asset | getAssetId(): ?string | setAssetId(?string assetId): void |
| `assetName` | `string` | Required | The name of the asset | getAssetName(): string | setAssetName(string assetName): void |
| `assetTypeId` | `?string` | Optional | The Xero-generated Id for the asset type | getAssetTypeId(): ?string | setAssetTypeId(?string assetTypeId): void |
| `assetNumber` | `?string` | Optional | Must be unique. | getAssetNumber(): ?string | setAssetNumber(?string assetNumber): void |
| `purchaseDate` | `?DateTime` | Optional | The date the asset was purchased YYYY-MM-DD | getPurchaseDate(): ?\DateTime | setPurchaseDate(?\DateTime purchaseDate): void |
| `purchasePrice` | `?float` | Optional | The purchase price of the asset | getPurchasePrice(): ?float | setPurchasePrice(?float purchasePrice): void |
| `disposalDate` | `?DateTime` | Optional | The date the asset was disposed | getDisposalDate(): ?\DateTime | setDisposalDate(?\DateTime disposalDate): void |
| `disposalPrice` | `?float` | Optional | The price the asset was disposed at | getDisposalPrice(): ?float | setDisposalPrice(?float disposalPrice): void |
| `assetStatus` | [`?string(AssetStatus)`](../../doc/models/asset-status.md) | Optional | See Asset Status Codes. | getAssetStatus(): ?string | setAssetStatus(?string assetStatus): void |
| `warrantyExpiryDate` | `?string` | Optional | The date the asset’s warranty expires (if needed) YYYY-MM-DD | getWarrantyExpiryDate(): ?string | setWarrantyExpiryDate(?string warrantyExpiryDate): void |
| `serialNumber` | `?string` | Optional | The asset's serial number | getSerialNumber(): ?string | setSerialNumber(?string serialNumber): void |
| `bookDepreciationSetting` | [`?BookDepreciationSetting`](../../doc/models/book-depreciation-setting.md) | Optional | - | getBookDepreciationSetting(): ?BookDepreciationSetting | setBookDepreciationSetting(?BookDepreciationSetting bookDepreciationSetting): void |
| `bookDepreciationDetail` | [`?BookDepreciationDetail`](../../doc/models/book-depreciation-detail.md) | Optional | - | getBookDepreciationDetail(): ?BookDepreciationDetail | setBookDepreciationDetail(?BookDepreciationDetail bookDepreciationDetail): void |
| `canRollback` | `?bool` | Optional | Boolean to indicate whether depreciation can be rolled back for this asset individually. This is true if it doesn't have 'legacy' journal entries and if there is no lock period that would prevent this asset from rolling back. | getCanRollback(): ?bool | setCanRollback(?bool canRollback): void |
| `accountingBookValue` | `?float` | Optional | The accounting value of the asset | getAccountingBookValue(): ?float | setAccountingBookValue(?float accountingBookValue): void |
| `isDeleteEnabledForDate` | `?bool` | Optional | Boolean to indicate whether delete is enabled | getIsDeleteEnabledForDate(): ?bool | setIsDeleteEnabledForDate(?bool isDeleteEnabledForDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "assetId": "3b5b3a38-5649-495f-87a1-14a4e5918634",
  "assetName": "Awesome Truck 3",
  "assetTypeId": "3b5b3a38-5649-495f-87a1-14a4e5918634",
  "assetNumber": "FA-0013",
  "purchaseDate": "07/01/2015 00:00:00",
  "purchasePrice": 1000.0,
  "disposalDate": "07/01/2020 00:00:00",
  "disposalPrice": 1.0,
  "assetStatus": "Draft",
  "warrantyExpiryDate": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "serialNumber": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "canRollback": true,
  "accountingBookValue": 0,
  "isDeleteEnabledForDate": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

