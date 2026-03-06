
# Currencies

*This model accepts additional fields of type array.*

## Structure

`Currencies`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currencies` | [`?(Currency[])`](../../doc/models/currency.md) | Optional | - | getCurrencies(): ?array | setCurrencies(?array currencies): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Currencies": [
    {
      "Code": "QAR",
      "Description": "Description4",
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

