
# Invoice

Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)

*This model accepts additional fields of type array.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type3)`](../../doc/models/type-3.md) | Optional | See Invoice Types | getType(): ?string | setType(?string type): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See LineItems | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `date` | `?string` | Optional | Date invoice was issued – YYYY-MM-DD. If the Date element is not specified it will default to the current date based on the timezone setting of the organisation | getDate(): ?string | setDate(?string date): void |
| `dueDate` | `?string` | Optional | Date invoice is due – YYYY-MM-DD | getDueDate(): ?string | setDueDate(?string dueDate): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `invoiceNumber` | `?string` | Optional | ACCREC – Unique alpha numeric code identifying invoice (when missing will auto-generate from your Organisation Invoice Settings) (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getInvoiceNumber(): ?string | setInvoiceNumber(?string invoiceNumber): void |
| `reference` | `?string` | Optional | ACCREC only – additional reference number | getReference(): ?string | setReference(?string reference): void |
| `brandingThemeId` | `?string` | Optional | See BrandingThemes | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `url` | `?string` | Optional | URL link to a source document – shown as “Go to [appName]” in the Xero app | getUrl(): ?string | setUrl(?string url): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `currencyRate` | `?float` | Optional | The currency rate for a multicurrency invoice. If no rate is specified, the XE.com day rate is used. (max length = [18].[6]) | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `status` | [`?string(Status3)`](../../doc/models/status-3.md) | Optional | See Invoice Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `sentToContact` | `?bool` | Optional | Boolean to set whether the invoice in the Xero app should be marked as “sent”. This can be set only on invoices that have been approved | getSentToContact(): ?bool | setSentToContact(?bool sentToContact): void |
| `expectedPaymentDate` | `?string` | Optional | Shown on sales invoices (Accounts Receivable) when this has been set | getExpectedPaymentDate(): ?string | setExpectedPaymentDate(?string expectedPaymentDate): void |
| `plannedPaymentDate` | `?string` | Optional | Shown on bills (Accounts Payable) when this has been set | getPlannedPaymentDate(): ?string | setPlannedPaymentDate(?string plannedPaymentDate): void |
| `cisDeduction` | `?float` | Optional | CIS deduction for UK contractors | getCisDeduction(): ?float | setCisDeduction(?float cisDeduction): void |
| `cisRate` | `?float` | Optional | CIS Deduction rate for the organisation | getCisRate(): ?float | setCisRate(?float cisRate): void |
| `subTotal` | `?float` | Optional | Total of invoice excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on invoice | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of Invoice tax inclusive (i.e. SubTotal + TotalTax). This will be ignored if it doesn’t equal the sum of the LineAmounts | getTotal(): ?float | setTotal(?float total): void |
| `totalDiscount` | `?float` | Optional | Total of discounts applied on the invoice line items | getTotalDiscount(): ?float | setTotalDiscount(?float totalDiscount): void |
| `invoiceId` | `?string` | Optional | Xero generated unique identifier for invoice | getInvoiceId(): ?string | setInvoiceId(?string invoiceId): void |
| `repeatingInvoiceId` | `?string` | Optional | Xero generated unique identifier for repeating invoices | getRepeatingInvoiceId(): ?string | setRepeatingInvoiceId(?string repeatingInvoiceId): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if an invoice has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `isDiscounted` | `?bool` | Optional | boolean to indicate if an invoice has a discount | getIsDiscounted(): ?bool | setIsDiscounted(?bool isDiscounted): void |
| `payments` | [`?(Payment[])`](../../doc/models/payment.md) | Optional | See Payments | getPayments(): ?array | setPayments(?array payments): void |
| `prepayments` | [`?(Prepayment[])`](../../doc/models/prepayment.md) | Optional | See Prepayments | getPrepayments(): ?array | setPrepayments(?array prepayments): void |
| `overpayments` | [`?(Overpayment[])`](../../doc/models/overpayment.md) | Optional | See Overpayments | getOverpayments(): ?array | setOverpayments(?array overpayments): void |
| `amountDue` | `?float` | Optional | Amount remaining to be paid on invoice | getAmountDue(): ?float | setAmountDue(?float amountDue): void |
| `amountPaid` | `?float` | Optional | Sum of payments received for invoice | getAmountPaid(): ?float | setAmountPaid(?float amountPaid): void |
| `fullyPaidOnDate` | `?string` | Optional | The date the invoice was fully paid. Only returned on fully paid invoices | getFullyPaidOnDate(): ?string | setFullyPaidOnDate(?string fullyPaidOnDate): void |
| `amountCredited` | `?float` | Optional | Sum of all credit notes, over-payments and pre-payments applied to invoice | getAmountCredited(): ?float | setAmountCredited(?float amountCredited): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `creditNotes` | [`?(CreditNote[])`](../../doc/models/credit-note.md) | Optional | Details of credit notes that have been applied to an invoice | getCreditNotes(): ?array | setCreditNotes(?array creditNotes): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `hasErrors` | `?bool` | Optional | A boolean to indicate if a invoice has an validation errors<br><br>**Default**: `false` | getHasErrors(): ?bool | setHasErrors(?bool hasErrors): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `invoiceAddresses` | [`?(InvoiceAddress[])`](../../doc/models/invoice-address.md) | Optional | An array of addresses used to auto calculate sales tax | getInvoiceAddresses(): ?array | setInvoiceAddresses(?array invoiceAddresses): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

