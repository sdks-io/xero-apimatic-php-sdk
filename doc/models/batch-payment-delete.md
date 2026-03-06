
# Batch Payment Delete

Find out more here: [http://developer.xero.com/documentation/api/accounting/batchpayments](http://developer.xero.com/documentation/api/accounting/batchpayments)

*This model accepts additional fields of type array.*

## Structure

`BatchPaymentDelete`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `batchPaymentId` | `string` | Required | The Xero generated unique identifier for the bank transaction (read-only) | getBatchPaymentId(): string | setBatchPaymentId(string batchPaymentId): void |
| `status` | `string` | Required | The status of the batch payment.<br><br>**Default**: `'DELETED'` | getStatus(): string | setStatus(string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "BatchPaymentID": "00002376-0000-0000-0000-000000000000",
  "Status": "DELETED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

