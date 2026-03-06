
# Pagination

*This model accepts additional fields of type array.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `page` | `?int` | Optional | - | getPage(): ?int | setPage(?int page): void |
| `pageSize` | `?int` | Optional | - | getPageSize(): ?int | setPageSize(?int pageSize): void |
| `pageCount` | `?int` | Optional | - | getPageCount(): ?int | setPageCount(?int pageCount): void |
| `itemCount` | `?int` | Optional | - | getItemCount(): ?int | setItemCount(?int itemCount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "page": 180,
  "pageSize": 244,
  "pageCount": 22,
  "itemCount": 186,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

