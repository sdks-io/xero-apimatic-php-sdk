
# Invoice Reminders

*This model accepts additional fields of type array.*

## Structure

`InvoiceReminders`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `invoiceReminders` | [`?(InvoiceReminder[])`](../../doc/models/invoice-reminder.md) | Optional | - | getInvoiceReminders(): ?array | setInvoiceReminders(?array invoiceReminders): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "InvoiceReminders": [
    {
      "Enabled": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Enabled": false,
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

