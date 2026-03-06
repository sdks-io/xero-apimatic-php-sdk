
# Request Empty

Find out more here: [http://developer.xero.com/documentation/api/invoice/](http://developer.xero.com/documentation/api/invoice/)

*This model accepts additional fields of type array.*

## Structure

`RequestEmpty`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `?string` | Optional | Need at least one field to create an empty JSON payload | getStatus(): ?string | setStatus(?string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Status": "Status4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

