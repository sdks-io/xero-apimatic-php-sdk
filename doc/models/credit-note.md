
# Credit Note

Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)

*This model accepts additional fields of type array.*

## Structure

`CreditNote`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type6)`](../../doc/models/type-6.md) | Optional | See Credit Note Types | getType(): ?string | setType(?string type): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `date` | `?string` | Optional | The date the credit note is issued YYYY-MM-DD. If the Date element is not specified then it will default to the current date based on the timezone setting of the organisation | getDate(): ?string | setDate(?string date): void |
| `dueDate` | `?string` | Optional | Date invoice is due – YYYY-MM-DD | getDueDate(): ?string | setDueDate(?string dueDate): void |
| `status` | [`?string(Status6)`](../../doc/models/status-6.md) | Optional | See Credit Note Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See Invoice Line Items | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `subTotal` | `?float` | Optional | The subtotal of the credit note excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | The total tax on the credit note | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | The total of the Credit Note(subtotal + total tax) | getTotal(): ?float | setTotal(?float total): void |
| `cisDeduction` | `?float` | Optional | CIS deduction for UK contractors | getCisDeduction(): ?float | setCisDeduction(?float cisDeduction): void |
| `cisRate` | `?float` | Optional | CIS Deduction rate for the organisation | getCisRate(): ?float | setCisRate(?float cisRate): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to the credit note | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `fullyPaidOnDate` | `?string` | Optional | Date when credit note was fully paid(UTC format) | getFullyPaidOnDate(): ?string | setFullyPaidOnDate(?string fullyPaidOnDate): void |
| `creditNoteId` | `?string` | Optional | Xero generated unique identifier | getCreditNoteId(): ?string | setCreditNoteId(?string creditNoteId): void |
| `creditNoteNumber` | `?string` | Optional | ACCRECCREDIT – Unique alpha numeric code identifying credit note (when missing will auto-generate from your Organisation Invoice Settings) | getCreditNoteNumber(): ?string | setCreditNoteNumber(?string creditNoteNumber): void |
| `reference` | `?string` | Optional | ACCRECCREDIT only – additional reference number | getReference(): ?string | setReference(?string reference): void |
| `sentToContact` | `?bool` | Optional | Boolean to set whether the credit note in the Xero app should be marked as “sent”. This can be set only on credit notes that have been approved | getSentToContact(): ?bool | setSentToContact(?bool sentToContact): void |
| `currencyRate` | `?float` | Optional | The currency rate for a multicurrency invoice. If no rate is specified, the XE.com day rate is used | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `remainingCredit` | `?float` | Optional | The remaining credit balance on the Credit Note | getRemainingCredit(): ?float | setRemainingCredit(?float remainingCredit): void |
| `allocations` | [`?(Allocation[])`](../../doc/models/allocation.md) | Optional | See Allocations | getAllocations(): ?array | setAllocations(?array allocations): void |
| `appliedAmount` | `?float` | Optional | The amount of applied to an invoice | getAppliedAmount(): ?float | setAppliedAmount(?float appliedAmount): void |
| `payments` | [`?(Payment[])`](../../doc/models/payment.md) | Optional | See Payments | getPayments(): ?array | setPayments(?array payments): void |
| `brandingThemeId` | `?string` | Optional | See BrandingThemes | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if a credit note has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `hasErrors` | `?bool` | Optional | A boolean to indicate if a credit note has an validation errors<br><br>**Default**: `false` | getHasErrors(): ?bool | setHasErrors(?bool hasErrors): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `invoiceAddresses` | [`?(InvoiceAddress[])`](../../doc/models/invoice-address.md) | Optional | An array of addresses used to auto calculate sales tax | getInvoiceAddresses(): ?array | setInvoiceAddresses(?array invoiceAddresses): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "AppliedAmount": 2,
  "HasAttachments": false,
  "HasErrors": false,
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
}
```

