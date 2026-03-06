
# Statements Error Exception

Find out more here: [https://developer.xero.com/documentation/bank-feeds-api/statements](https://developer.xero.com/documentation/bank-feeds-api/statements)

*This model accepts additional fields of type array.*

## Structure

`StatementsErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pagination` | [`?Pagination`](../../doc/models/pagination.md) | Optional | - | getPagination(): ?Pagination | setPagination(?Pagination pagination): void |
| `items` | [`?(Statement[])`](../../doc/models/statement.md) | Optional | - | getItems(): ?array | setItems(?array items): void |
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
      "feedConnectionId": "00000f42-0000-0000-0000-000000000000",
      "status": "REJECTED",
      "startDate": "2016-03-13",
      "endDate": "2016-03-13",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "00000422-0000-0000-0000-000000000000",
      "feedConnectionId": "00000f42-0000-0000-0000-000000000000",
      "status": "REJECTED",
      "startDate": "2016-03-13",
      "endDate": "2016-03-13",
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

