
# Currency

Find out more here: [http://developer.xero.com/documentation/api/currencies/](http://developer.xero.com/documentation/api/currencies/)

*This model accepts additional fields of type array.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCode(): ?string | setCode(?string code): void |
| `description` | `?string` | Optional | Name of Currency | getDescription(): ?string | setDescription(?string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Code": "THB",
  "Description": "Description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

