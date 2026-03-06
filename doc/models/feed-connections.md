
# Feed Connections

Find out more here: [https://developer.xero.com/documentation/bank-feeds-api/feed-connections](https://developer.xero.com/documentation/bank-feeds-api/feed-connections)

*This model accepts additional fields of type array.*

## Structure

`FeedConnections`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pagination` | [`?Pagination`](../../doc/models/pagination.md) | Optional | - | getPagination(): ?Pagination | setPagination(?Pagination pagination): void |
| `items` | [`?(FeedConnection[])`](../../doc/models/feed-connection.md) | Optional | - | getItems(): ?array | setItems(?array items): void |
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
      "id": "00000422-0000-0000-0000-000000000000",
      "accountToken": "accountToken0",
      "accountNumber": "accountNumber4",
      "accountName": "accountName2",
      "accountId": "00000756-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "00000422-0000-0000-0000-000000000000",
      "accountToken": "accountToken0",
      "accountNumber": "accountNumber4",
      "accountName": "accountName2",
      "accountId": "00000756-0000-0000-0000-000000000000",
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

