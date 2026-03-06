
# Assets

*This model accepts additional fields of type array.*

## Structure

`Assets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pagination` | [`?Pagination`](../../doc/models/pagination.md) | Optional | - | getPagination(): ?Pagination | setPagination(?Pagination pagination): void |
| `items` | [`?(Asset[])`](../../doc/models/asset.md) | Optional | - | getItems(): ?array | setItems(?array items): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "pagination": {
    "page": 222,
    "pageSize": 134,
    "pageCount": 168,
    "itemCount": 216,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "items": [
    {
      "assetId": "00000164-0000-0000-0000-000000000000",
      "assetName": "assetName2",
      "assetTypeId": "00000a5c-0000-0000-0000-000000000000",
      "assetNumber": "assetNumber8",
      "purchaseDate": "2016-03-13",
      "purchasePrice": 83.36,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "assetId": "00000164-0000-0000-0000-000000000000",
      "assetName": "assetName2",
      "assetTypeId": "00000a5c-0000-0000-0000-000000000000",
      "assetNumber": "assetNumber8",
      "purchaseDate": "2016-03-13",
      "purchasePrice": 83.36,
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

