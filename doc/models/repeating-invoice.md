
# Repeating Invoice

Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)

*This model accepts additional fields of type array.*

## Structure

`RepeatingInvoice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`?string(Type10)`](../../doc/models/type-10.md) | Optional | See Invoice Types | getType(): ?string | setType(?string type): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `schedule` | [`?Schedule`](../../doc/models/schedule.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/) | getSchedule(): ?Schedule | setSchedule(?Schedule schedule): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See LineItems | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `reference` | `?string` | Optional | ACCREC only – additional reference number | getReference(): ?string | setReference(?string reference): void |
| `brandingThemeId` | `?string` | Optional | See BrandingThemes | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `status` | [`?string(Status18)`](../../doc/models/status-18.md) | Optional | One of the following - DRAFT or AUTHORISED – See Invoice Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `subTotal` | `?float` | Optional | Total of invoice excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on invoice | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of Invoice tax inclusive (i.e. SubTotal + TotalTax) | getTotal(): ?float | setTotal(?float total): void |
| `repeatingInvoiceId` | `?string` | Optional | Xero generated unique identifier for repeating invoice template | getRepeatingInvoiceId(): ?string | setRepeatingInvoiceId(?string repeatingInvoiceId): void |
| `id` | `?string` | Optional | Xero generated unique identifier for repeating invoice template | getId(): ?string | setId(?string id): void |
| `hasAttachments` | `?bool` | Optional | Boolean to indicate if an invoice has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `approvedForSending` | `?bool` | Optional | Boolean to indicate whether the invoice has been approved for sending<br><br>**Default**: `false` | getApprovedForSending(): ?bool | setApprovedForSending(?bool approvedForSending): void |
| `sendCopy` | `?bool` | Optional | Boolean to indicate whether a copy is sent to sender's email<br><br>**Default**: `false` | getSendCopy(): ?bool | setSendCopy(?bool sendCopy): void |
| `markAsSent` | `?bool` | Optional | Boolean to indicate whether the invoice in the Xero app displays as "sent"<br><br>**Default**: `false` | getMarkAsSent(): ?bool | setMarkAsSent(?bool markAsSent): void |
| `includePdf` | `?bool` | Optional | Boolean to indicate whether to include PDF attachment<br><br>**Default**: `false` | getIncludePdf(): ?bool | setIncludePdf(?bool includePdf): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "HasAttachments": false,
  "ApprovedForSending": false,
  "SendCopy": false,
  "MarkAsSent": false,
  "IncludePDF": false,
  "Type": "ACCPAY",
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
  "Schedule": {
    "Period": 232,
    "Unit": "WEEKLY",
    "DueDate": 188,
    "DueDateType": "OFCURRENTMONTH",
    "StartDate": "StartDate8",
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
    }
  ],
  "LineAmountTypes": "Inclusive",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

