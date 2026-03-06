
# Amount

*This model accepts additional fields of type array.*

## Structure

`Amount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currency` | [`?string(CurrencyCode1)`](../../doc/models/currency-code-1.md) | Optional | 3 letter alpha code for the ISO-4217 currency code, e.g. USD, AUD. | getCurrency(): ?string | setCurrency(?string currency): void |
| `value` | `?float` | Optional | - | getValue(): ?float | setValue(?float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "currency": "AUD",
  "value": 1.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

