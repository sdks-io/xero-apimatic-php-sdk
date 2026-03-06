
# End Balance

The StartBalance plus all the Statement Line Amounts should be equal to the EndBalance Amount.

*This model accepts additional fields of type array.*

## Structure

`EndBalance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Optional | - | getAmount(): ?float | setAmount(?float amount): void |
| `creditDebitIndicator` | [`?string(CreditDebitIndicator)`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. | getCreditDebitIndicator(): ?string | setCreditDebitIndicator(?string creditDebitIndicator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 10.134,
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

