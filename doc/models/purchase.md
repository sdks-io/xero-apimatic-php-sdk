
# Purchase

Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/)

*This model accepts additional fields of type array.*

## Structure

`Purchase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `unitPrice` | `?float` | Optional | Unit Price of the item. By default UnitPrice is rounded to two decimal places. You can use 4 decimal places by adding the unitdp=4 querystring parameter to your request. | getUnitPrice(): ?float | setUnitPrice(?float unitPrice): void |
| `accountCode` | `?string` | Optional | Default account code to be used for purchased/sale. Not applicable to the purchase details of tracked items | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `cogsAccountCode` | `?string` | Optional | Cost of goods sold account. Only applicable to the purchase details of tracked items. | getCogsAccountCode(): ?string | setCogsAccountCode(?string cogsAccountCode): void |
| `taxType` | `?string` | Optional | The tax type from TaxRates | getTaxType(): ?string | setTaxType(?string taxType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UnitPrice": 119.26,
  "AccountCode": "AccountCode6",
  "COGSAccountCode": "COGSAccountCode4",
  "TaxType": "TaxType6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

