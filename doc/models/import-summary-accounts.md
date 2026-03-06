
# Import Summary Accounts

A summary of the accounts changes

*This model accepts additional fields of type array.*

## Structure

`ImportSummaryAccounts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `total` | `?int` | Optional | The total number of accounts in the org | getTotal(): ?int | setTotal(?int total): void |
| `new` | `?int` | Optional | The number of new accounts created | getNew(): ?int | setNew(?int new): void |
| `updated` | `?int` | Optional | The number of accounts updated | getUpdated(): ?int | setUpdated(?int updated): void |
| `deleted` | `?int` | Optional | The number of accounts deleted | getDeleted(): ?int | setDeleted(?int deleted): void |
| `locked` | `?int` | Optional | The number of locked accounts | getLocked(): ?int | setLocked(?int locked): void |
| `system` | `?int` | Optional | The number of system accounts | getSystem(): ?int | setSystem(?int system): void |
| `errored` | `?int` | Optional | The number of accounts that had an error | getErrored(): ?int | setErrored(?int errored): void |
| `present` | `?bool` | Optional | - | getPresent(): ?bool | setPresent(?bool present): void |
| `newOrUpdated` | `?int` | Optional | The number of new or updated accounts | getNewOrUpdated(): ?int | setNewOrUpdated(?int newOrUpdated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Total": 6,
  "New": 224,
  "Updated": 216,
  "Deleted": 152,
  "Locked": 122,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

