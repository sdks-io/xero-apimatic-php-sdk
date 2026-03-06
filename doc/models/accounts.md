
# Accounts

*This model accepts additional fields of type array.*

## Structure

`Accounts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accounts` | [`?(Account[])`](../../doc/models/account.md) | Optional | - | getAccounts(): ?array | setAccounts(?array accounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Accounts": [
    {
      "Code": "Code6",
      "Name": "Name6",
      "AccountID": "000025be-0000-0000-0000-000000000000",
      "Type": "BANK",
      "BankAccountNumber": "BankAccountNumber6",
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

