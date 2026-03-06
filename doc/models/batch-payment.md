
# Batch Payment

Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/)

*This model accepts additional fields of type array.*

## Structure

`BatchPayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | [`?Account`](../../doc/models/account.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) | getAccount(): ?Account | setAccount(?Account account): void |
| `reference` | `?string` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `255` | getReference(): ?string | setReference(?string reference): void |
| `particulars` | `?string` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` | getParticulars(): ?string | setParticulars(?string particulars): void |
| `code` | `?string` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` | getCode(): ?string | setCode(?string code): void |
| `details` | `?string` | Optional | (Non-NZ Only) These details are sent to the org’s bank as a reference for the batch payment transaction. They will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement imported into Xero. Maximum field length = 18 | getDetails(): ?string | setDetails(?string details): void |
| `narrative` | `?string` | Optional | (UK Only) Only shows on the statement line in Xero. Max length =18<br><br>**Constraints**: *Maximum Length*: `18` | getNarrative(): ?string | setNarrative(?string narrative): void |
| `batchPaymentId` | `?string` | Optional | The Xero generated unique identifier for the bank transaction (read-only) | getBatchPaymentId(): ?string | setBatchPaymentId(?string batchPaymentId): void |
| `dateString` | `?string` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 | getDateString(): ?string | setDateString(?string dateString): void |
| `date` | `?string` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 | getDate(): ?string | setDate(?string date): void |
| `amount` | `?float` | Optional | The amount of the payment. Must be less than or equal to the outstanding amount owing on the invoice e.g. 200.00 | getAmount(): ?float | setAmount(?float amount): void |
| `payments` | [`?(Payment[])`](../../doc/models/payment.md) | Optional | An array of payments | getPayments(): ?array | setPayments(?array payments): void |
| `type` | [`?string(Type7)`](../../doc/models/type-7.md) | Optional | PAYBATCH for bill payments or RECBATCH for sales invoice payments (read-only) | getType(): ?string | setType(?string type): void |
| `status` | [`?string(Status8)`](../../doc/models/status-8.md) | Optional | AUTHORISED or DELETED (read-only). New batch payments will have a status of AUTHORISED. It is not possible to delete batch payments via the API. | getStatus(): ?string | setStatus(?string status): void |
| `totalAmount` | `?float` | Optional | The total of the payments that make up the batch (read-only) | getTotalAmount(): ?float | setTotalAmount(?float totalAmount): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to the payment | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `isReconciled` | `?bool` | Optional | Booelan that tells you if the batch payment has been reconciled (read-only) | getIsReconciled(): ?bool | setIsReconciled(?bool isReconciled): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "Account": {
    "Code": "Code8",
    "Name": "Name8",
    "AccountID": "00002304-0000-0000-0000-000000000000",
    "Type": "CURRLIAB",
    "BankAccountNumber": "BankAccountNumber8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Reference": "Reference0",
  "Particulars": "Particulars6",
  "Code": "Code8",
  "Details": "Details0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

