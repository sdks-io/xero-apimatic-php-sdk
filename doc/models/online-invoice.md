
# Online Invoice

Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)

*This model accepts additional fields of type array.*

## Structure

`OnlineInvoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `onlineInvoiceUrl` | `?string` | Optional | the URL to an online invoice | getOnlineInvoiceUrl(): ?string | setOnlineInvoiceUrl(?string onlineInvoiceUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

