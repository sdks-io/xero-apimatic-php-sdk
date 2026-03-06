
# Start Balance

The starting balance of the statement

*This model accepts additional fields of type array.*

## Structure

`StartBalance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Optional | decimal(19,4) unsigned Opening/closing balance amount. | getAmount(): ?float | setAmount(?float amount): void |
| `creditDebitIndicator` | [`?string(CreditDebitIndicator)`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. | getCreditDebitIndicator(): ?string | setCreditDebitIndicator(?string creditDebitIndicator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 9.0,
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

