
# Payment

Find out more here: [http://developer.xero.com/documentation/api/payments/](http://developer.xero.com/documentation/api/payments/)

*This model accepts additional fields of type array.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `invoice` | [`?Invoice`](../../doc/models/invoice.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/) | getInvoice(): ?Invoice | setInvoice(?Invoice invoice): void |
| `creditNote` | [`?CreditNote`](../../doc/models/credit-note.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/) | getCreditNote(): ?CreditNote | setCreditNote(?CreditNote creditNote): void |
| `prepayment` | [`?Prepayment`](../../doc/models/prepayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/) | getPrepayment(): ?Prepayment | setPrepayment(?Prepayment prepayment): void |
| `overpayment` | [`?Overpayment`](../../doc/models/overpayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/) | getOverpayment(): ?Overpayment | setOverpayment(?Overpayment overpayment): void |
| `invoiceNumber` | `?string` | Optional | Number of invoice or credit note you are applying payment to e.g.INV-4003 | getInvoiceNumber(): ?string | setInvoiceNumber(?string invoiceNumber): void |
| `creditNoteNumber` | `?string` | Optional | Number of invoice or credit note you are applying payment to e.g. INV-4003 | getCreditNoteNumber(): ?string | setCreditNoteNumber(?string creditNoteNumber): void |
| `batchPayment` | [`?BatchPayment`](../../doc/models/batch-payment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/) | getBatchPayment(): ?BatchPayment | setBatchPayment(?BatchPayment batchPayment): void |
| `account` | [`?Account`](../../doc/models/account.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) | getAccount(): ?Account | setAccount(?Account account): void |
| `code` | `?string` | Optional | Code of account you are using to make the payment e.g. 001 (note- not all accounts have a code value) | getCode(): ?string | setCode(?string code): void |
| `date` | `?string` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 | getDate(): ?string | setDate(?string date): void |
| `currencyRate` | `?float` | Optional | Exchange rate when payment is received. Only used for non base currency invoices and credit notes e.g. 0.7500 | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `amount` | `?float` | Optional | The amount of the payment. Must be less than or equal to the outstanding amount owing on the invoice e.g. 200.00 | getAmount(): ?float | setAmount(?float amount): void |
| `bankAmount` | `?float` | Optional | The amount of the payment in the currency of the bank account. | getBankAmount(): ?float | setBankAmount(?float bankAmount): void |
| `reference` | `?string` | Optional | An optional description for the payment e.g. Direct Debit | getReference(): ?string | setReference(?string reference): void |
| `isReconciled` | `?bool` | Optional | An optional parameter for the payment. A boolean indicating whether you would like the payment to be created as reconciled when using PUT, or whether a payment has been reconciled when using GET | getIsReconciled(): ?bool | setIsReconciled(?bool isReconciled): void |
| `status` | [`?string(Status7)`](../../doc/models/status-7.md) | Optional | The status of the payment. | getStatus(): ?string | setStatus(?string status): void |
| `paymentType` | [`?string(PaymentType)`](../../doc/models/payment-type.md) | Optional | See Payment Types. | getPaymentType(): ?string | setPaymentType(?string paymentType): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to the payment | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `paymentId` | `?string` | Optional | The Xero identifier for an Payment e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getPaymentId(): ?string | setPaymentId(?string paymentId): void |
| `batchPaymentId` | `?string` | Optional | Present if the payment was created as part of a batch. | getBatchPaymentId(): ?string | setBatchPaymentId(?string batchPaymentId): void |
| `bankAccountNumber` | `?string` | Optional | The suppliers bank account number the payment is being made to | getBankAccountNumber(): ?string | setBankAccountNumber(?string bankAccountNumber): void |
| `particulars` | `?string` | Optional | The suppliers bank account number the payment is being made to | getParticulars(): ?string | setParticulars(?string particulars): void |
| `details` | `?string` | Optional | The information to appear on the supplier's bank account | getDetails(): ?string | setDetails(?string details): void |
| `hasAccount` | `?bool` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` | getHasAccount(): ?bool | setHasAccount(?bool hasAccount): void |
| `hasValidationErrors` | `?bool` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` | getHasValidationErrors(): ?bool | setHasValidationErrors(?bool hasValidationErrors): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "PaymentID": "00000000-0000-0000-0000-000000000000",
  "BatchPaymentID": "00000000-0000-0000-0000-000000000000",
  "HasAccount": false,
  "HasValidationErrors": false,
  "Invoice": {
    "Type": "AROVERPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "LineItems": [
      {
        "LineItemID": "0000087e-0000-0000-0000-000000000000",
        "Description": "Description0",
        "Quantity": 154.72,
        "UnitAmount": 81.12,
        "ItemCode": "ItemCode6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "LineItemID": "0000087e-0000-0000-0000-000000000000",
        "Description": "Description0",
        "Quantity": 154.72,
        "UnitAmount": 81.12,
        "ItemCode": "ItemCode6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "Date": "Date8",
    "DueDate": "DueDate0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "CreditNote": {
    "Type": "ACCPAYCREDIT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date4",
    "DueDate": "DueDate6",
    "Status": "DRAFT",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Prepayment": {
    "Type": "RECEIVE-PREPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date2",
    "Status": "PAID",
    "LineAmountTypes": "NoTax",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Overpayment": {
    "Type": "AROVERPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date6",
    "Status": "AUTHORISED",
    "LineAmountTypes": "Exclusive",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "InvoiceNumber": "InvoiceNumber0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

