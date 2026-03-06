
# Batch Payment Delete by Url Param

Find out more here: [http://developer.xero.com/documentation/api/accounting/batchpayments](http://developer.xero.com/documentation/api/accounting/batchpayments)

*This model accepts additional fields of type array.*

## Structure

`BatchPaymentDeleteByUrlParam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | The status of the batch payment.<br><br>**Default**: `'DELETED'` | getStatus(): string | setStatus(string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Status": "DELETED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

