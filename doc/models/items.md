
# Items

*This model accepts additional fields of type array.*

## Structure

`Items`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `items` | [`?(Item[])`](../../doc/models/item.md) | Optional | - | getItems(): ?array | setItems(?array items): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Items": [
    {
      "Code": "Code0",
      "InventoryAssetAccountCode": "InventoryAssetAccountCode4",
      "Name": "Name0",
      "IsSold": false,
      "IsPurchased": false,
      "Description": "Description6",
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

