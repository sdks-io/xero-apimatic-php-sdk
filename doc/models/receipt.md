
# Receipt

Find out more here: [http://developer.xero.com/documentation/api/receipts/](http://developer.xero.com/documentation/api/receipts/)

*This model accepts additional fields of type array.*

## Structure

`Receipt`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `?string` | Optional | Date of receipt – YYYY-MM-DD | getDate(): ?string | setDate(?string date): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | - | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `user` | [`?User`](../../doc/models/user.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/) | getUser(): ?User | setUser(?User user): void |
| `reference` | `?string` | Optional | Additional reference number | getReference(): ?string | setReference(?string reference): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `subTotal` | `?float` | Optional | Total of receipt excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on receipt | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of receipt tax inclusive (i.e. SubTotal + TotalTax) | getTotal(): ?float | setTotal(?float total): void |
| `receiptId` | `?string` | Optional | Xero generated unique identifier for receipt | getReceiptId(): ?string | setReceiptId(?string receiptId): void |
| `status` | [`?string(Status13)`](../../doc/models/status-13.md) | Optional | Current status of receipt – see status types | getStatus(): ?string | setStatus(?string status): void |
| `receiptNumber` | `?string` | Optional | Xero generated sequence number for receipt in current claim for a given user | getReceiptNumber(): ?string | setReceiptNumber(?string receiptNumber): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if a receipt has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `url` | `?string` | Optional | URL link to a source document – shown as “Go to [appName]” in the Xero app | getUrl(): ?string | setUrl(?string url): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
  "Date": "Date2",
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
    }
  ],
  "User": {
    "UserID": "00000970-0000-0000-0000-000000000000",
    "EmailAddress": "EmailAddress2",
    "FirstName": "FirstName8",
    "LastName": "LastName2",
    "UpdatedDateUTC": "UpdatedDateUTC2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Reference": "Reference4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

