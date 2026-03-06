
# Conversion Balances

Balance supplied for each account that has a value as at the conversion date.

*This model accepts additional fields of type array.*

## Structure

`ConversionBalances`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountCode` | `?string` | Optional | The account code for a account | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `balance` | `?float` | Optional | The opening balances of the account. Debits are positive, credits are negative values | getBalance(): ?float | setBalance(?float balance): void |
| `balanceDetails` | [`?(BalanceDetails[])`](../../doc/models/balance-details.md) | Optional | - | getBalanceDetails(): ?array | setBalanceDetails(?array balanceDetails): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "AccountCode": "AccountCode6",
  "Balance": 44.3,
  "BalanceDetails": [
    {
      "Balance": 162.9,
      "CurrencyCode": "CurrencyCode2",
      "CurrencyRate": 208.22,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Balance": 162.9,
      "CurrencyCode": "CurrencyCode2",
      "CurrencyRate": 208.22,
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

