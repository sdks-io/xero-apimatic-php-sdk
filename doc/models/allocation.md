
# Allocation

Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)

*This model accepts additional fields of type array.*

## Structure

`Allocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `allocationId` | `?string` | Optional | Xero generated unique identifier | getAllocationId(): ?string | setAllocationId(?string allocationId): void |
| `invoice` | [`Invoice`](../../doc/models/invoice.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/) | getInvoice(): Invoice | setInvoice(Invoice invoice): void |
| `overpayment` | [`?Overpayment`](../../doc/models/overpayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/) | getOverpayment(): ?Overpayment | setOverpayment(?Overpayment overpayment): void |
| `prepayment` | [`?Prepayment`](../../doc/models/prepayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/) | getPrepayment(): ?Prepayment | setPrepayment(?Prepayment prepayment): void |
| `creditNote` | [`?CreditNote`](../../doc/models/credit-note.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/) | getCreditNote(): ?CreditNote | setCreditNote(?CreditNote creditNote): void |
| `amount` | `float` | Required | the amount being applied to the invoice | getAmount(): float | setAmount(float amount): void |
| `date` | `string` | Required | the date the allocation is applied YYYY-MM-DD. | getDate(): string | setDate(string date): void |
| `isDeleted` | `?bool` | Optional | A flag that returns true when the allocation is succesfully deleted | getIsDeleted(): ?bool | setIsDeleted(?bool isDeleted): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Invoice": {
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "HasErrors": false,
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
  "Amount": 13.02,
  "Date": "Date8",
  "AllocationID": "00000ef8-0000-0000-0000-000000000000",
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
  "IsDeleted": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

