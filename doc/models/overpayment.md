
# Overpayment

Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)

*This model accepts additional fields of type array.*

## Structure

`Overpayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type5)`](../../doc/models/type-5.md) | Optional | See Overpayment Types | getType(): ?string | setType(?string type): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `date` | `?string` | Optional | The date the overpayment is created YYYY-MM-DD | getDate(): ?string | setDate(?string date): void |
| `status` | [`?string(Status5)`](../../doc/models/status-5.md) | Optional | See Overpayment Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See Overpayment Line Items | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `subTotal` | `?float` | Optional | The subtotal of the overpayment excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | The total tax on the overpayment | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | The total of the overpayment (subtotal + total tax) | getTotal(): ?float | setTotal(?float total): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to the overpayment | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `overpaymentId` | `?string` | Optional | Xero generated unique identifier | getOverpaymentId(): ?string | setOverpaymentId(?string overpaymentId): void |
| `currencyRate` | `?float` | Optional | The currency rate for a multicurrency overpayment. If no rate is specified, the XE.com day rate is used | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `remainingCredit` | `?float` | Optional | The remaining credit balance on the overpayment | getRemainingCredit(): ?float | setRemainingCredit(?float remainingCredit): void |
| `allocations` | [`?(Allocation[])`](../../doc/models/allocation.md) | Optional | See Allocations | getAllocations(): ?array | setAllocations(?array allocations): void |
| `appliedAmount` | `?float` | Optional | The amount of applied to an invoice | getAppliedAmount(): ?float | setAppliedAmount(?float appliedAmount): void |
| `payments` | [`?(Payment[])`](../../doc/models/payment.md) | Optional | See Payments | getPayments(): ?array | setPayments(?array payments): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if a overpayment has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `reference` | `?string` | Optional | An optional description for Overpayment | getReference(): ?string | setReference(?string reference): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | See Attachments | getAttachments(): ?array | setAttachments(?array attachments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "AppliedAmount": 2,
  "HasAttachments": false,
  "Reference": "Ref for payment",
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
}
```

