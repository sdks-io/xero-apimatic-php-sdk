
# Budget Balance

*This model accepts additional fields of type array.*

## Structure

`BudgetBalance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `period` | `?string` | Optional | Period the amount applies to (e.g. “2019-08”) | getPeriod(): ?string | setPeriod(?string period): void |
| `amount` | `?float` | Optional | LineItem Quantity | getAmount(): ?float | setAmount(?float amount): void |
| `unitAmount` | `?float` | Optional | Budgeted amount | getUnitAmount(): ?float | setUnitAmount(?float unitAmount): void |
| `notes` | `?string` | Optional | Any footnotes associated with this balance<br><br>**Constraints**: *Maximum Length*: `255` | getNotes(): ?string | setNotes(?string notes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Period": "Period8",
  "Amount": 14.58,
  "UnitAmount": 144.32,
  "Notes": "Notes8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

