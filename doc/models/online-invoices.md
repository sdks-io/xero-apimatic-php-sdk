
# Online Invoices

*This model accepts additional fields of type array.*

## Structure

`OnlineInvoices`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `onlineInvoices` | [`?(OnlineInvoice[])`](../../doc/models/online-invoice.md) | Optional | - | getOnlineInvoices(): ?array | setOnlineInvoices(?array onlineInvoices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "OnlineInvoices": [
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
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

