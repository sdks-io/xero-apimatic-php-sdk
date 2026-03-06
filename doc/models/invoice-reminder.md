
# Invoice Reminder

Find out more here: [http://developer.xero.com/documentation/api/invoice-reminders/](http://developer.xero.com/documentation/api/invoice-reminders/)

*This model accepts additional fields of type array.*

## Structure

`InvoiceReminder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `enabled` | `?bool` | Optional | setting for on or off | getEnabled(): ?bool | setEnabled(?bool enabled): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

