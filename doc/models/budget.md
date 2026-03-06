
# Budget

Find out more here: [http://developer.xero.com/documentation/api/budgets/](http://developer.xero.com/documentation/api/budgets/)

*This model accepts additional fields of type array.*

## Structure

`Budget`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `budgetId` | `?string` | Optional | Xero identifier | getBudgetId(): ?string | setBudgetId(?string budgetId): void |
| `type` | [`?string(Type8)`](../../doc/models/type-8.md) | Optional | Type of Budget. OVERALL or TRACKING | getType(): ?string | setType(?string type): void |
| `description` | `?string` | Optional | The Budget description<br><br>**Constraints**: *Maximum Length*: `255` | getDescription(): ?string | setDescription(?string description): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to budget | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `budgetLines` | [`?(BudgetLine[])`](../../doc/models/budget-line.md) | Optional | - | getBudgetLines(): ?array | setBudgetLines(?array budgetLines): void |
| `tracking` | [`?(TrackingCategory[])`](../../doc/models/tracking-category.md) | Optional | - | getTracking(): ?array | setTracking(?array tracking): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "BudgetID": "0000229a-0000-0000-0000-000000000000",
  "Type": "OVERALL",
  "Description": "Description0",
  "BudgetLines": [
    {
      "AccountID": "00001488-0000-0000-0000-000000000000",
      "AccountCode": "AccountCode6",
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
    },
    {
      "AccountID": "00001488-0000-0000-0000-000000000000",
      "AccountCode": "AccountCode6",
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
    },
    {
      "AccountID": "00001488-0000-0000-0000-000000000000",
      "AccountCode": "AccountCode6",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

