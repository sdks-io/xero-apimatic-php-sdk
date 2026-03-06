
# Budget Line

Find out more here: [http://developer.xero.com/documentation/api/budgets/](http://developer.xero.com/documentation/api/budgets/)

*This model accepts additional fields of type array.*

## Structure

`BudgetLine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `?string` | Optional | See Accounts | getAccountId(): ?string | setAccountId(?string accountId): void |
| `accountCode` | `?string` | Optional | See Accounts | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `budgetBalances` | [`?(BudgetBalance[])`](../../doc/models/budget-balance.md) | Optional | - | getBudgetBalances(): ?array | setBudgetBalances(?array budgetBalances): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "AccountCode": "090",
  "AccountID": "00001a24-0000-0000-0000-000000000000",
  "BudgetBalances": [
    {
      "Period": "Period8",
      "Amount": 3.28,
      "UnitAmount": 133.02,
      "Notes": "Notes8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Period": "Period8",
      "Amount": 3.28,
      "UnitAmount": 133.02,
      "Notes": "Notes8",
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

