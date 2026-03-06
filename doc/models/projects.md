
# Projects

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type array.*

## Structure

`Projects`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pagination` | [`?Pagination`](../../doc/models/pagination.md) | Optional | - | getPagination(): ?Pagination | setPagination(?Pagination pagination): void |
| `items` | [`?(Project[])`](../../doc/models/project.md) | Optional | - | getItems(): ?array | setItems(?array items): void |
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
      "projectId": "000003dc-0000-0000-0000-000000000000",
      "contactId": "0000162c-0000-0000-0000-000000000000",
      "name": "name8",
      "currencyCode": "AMD",
      "minutesLogged": 138,
      "totalTaskAmount": {
        "currency": "ERN",
        "value": 5.52,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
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

