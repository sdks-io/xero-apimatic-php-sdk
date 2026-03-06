
# Bill

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type array.*

## Structure

`Bill`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `day` | `?int` | Optional | Day of Month (0-31) | getDay(): ?int | setDay(?int day): void |
| `type` | [`?string(PaymentTermType)`](../../doc/models/payment-term-type.md) | Optional | - | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Day": 184,
  "Type": "DAYSAFTERBILLDATE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

