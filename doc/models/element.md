
# Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type array.*

## Structure

`Element`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Array of Validation Error message | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `batchPaymentId` | `?string` | Optional | Unique ID for batch payment object with validation error | getBatchPaymentId(): ?string | setBatchPaymentId(?string batchPaymentId): void |
| `bankTransactionId` | `?string` | Optional | - | getBankTransactionId(): ?string | setBankTransactionId(?string bankTransactionId): void |
| `creditNoteId` | `?string` | Optional | - | getCreditNoteId(): ?string | setCreditNoteId(?string creditNoteId): void |
| `contactId` | `?string` | Optional | - | getContactId(): ?string | setContactId(?string contactId): void |
| `invoiceId` | `?string` | Optional | - | getInvoiceId(): ?string | setInvoiceId(?string invoiceId): void |
| `itemId` | `?string` | Optional | - | getItemId(): ?string | setItemId(?string itemId): void |
| `purchaseOrderId` | `?string` | Optional | - | getPurchaseOrderId(): ?string | setPurchaseOrderId(?string purchaseOrderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ValidationErrors": [
    {
      "Message": "Message8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "BatchPaymentID": "00001a84-0000-0000-0000-000000000000",
  "BankTransactionID": "00002154-0000-0000-0000-000000000000",
  "CreditNoteID": "00000b06-0000-0000-0000-000000000000",
  "ContactID": "000022d6-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

