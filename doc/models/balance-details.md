
# Balance Details

An array to specify multiple currency balances of an account

*This model accepts additional fields of type array.*

## Structure

`BalanceDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `balance` | `?float` | Optional | The opening balances of the account. Debits are positive, credits are negative values | getBalance(): ?float | setBalance(?float balance): void |
| `currencyCode` | `?string` | Optional | The currency of the balance (Not required for base currency) | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `currencyRate` | `?float` | Optional | (Optional) Exchange rate to base currency when money is spent or received. If not specified, XE rate for the day is applied | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Balance": 162.9,
  "CurrencyCode": "CurrencyCode2",
  "CurrencyRate": 208.22,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

