
# Accounts Receivable

*This model accepts additional fields of type array.*

## Structure

`AccountsReceivable`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `outstanding` | `?float` | Optional | - | getOutstanding(): ?float | setOutstanding(?float outstanding): void |
| `overdue` | `?float` | Optional | - | getOverdue(): ?float | setOverdue(?float overdue): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Outstanding": 82.0,
  "Overdue": 213.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

