
# Balances

The raw AccountsReceivable(sales invoices) and AccountsPayable(bills) outstanding and overdue amounts, not converted to base currency (read only)

*This model accepts additional fields of type array.*

## Structure

`Balances`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountsReceivable` | [`?AccountsReceivable`](../../doc/models/accounts-receivable.md) | Optional | - | getAccountsReceivable(): ?AccountsReceivable | setAccountsReceivable(?AccountsReceivable accountsReceivable): void |
| `accountsPayable` | [`?AccountsPayable`](../../doc/models/accounts-payable.md) | Optional | - | getAccountsPayable(): ?AccountsPayable | setAccountsPayable(?AccountsPayable accountsPayable): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "AccountsReceivable": {
    "Outstanding": 82.0,
    "Overdue": 213.02,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "AccountsPayable": {
    "Outstanding": 161.92,
    "Overdue": 36.94,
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
```

