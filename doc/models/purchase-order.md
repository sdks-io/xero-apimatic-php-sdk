
# Purchase Order

Find out more here: [http://developer.xero.com/documentation/api/purchase-orders/](http://developer.xero.com/documentation/api/purchase-orders/)

*This model accepts additional fields of type array.*

## Structure

`PurchaseOrder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See LineItems | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `date` | `?string` | Optional | Date purchase order was issued – YYYY-MM-DD. If the Date element is not specified then it will default to the current date based on the timezone setting of the organisation | getDate(): ?string | setDate(?string date): void |
| `deliveryDate` | `?string` | Optional | Date the goods are to be delivered – YYYY-MM-DD | getDeliveryDate(): ?string | setDeliveryDate(?string deliveryDate): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `purchaseOrderNumber` | `?string` | Optional | Unique alpha numeric code identifying purchase order (when missing will auto-generate from your Organisation Invoice Settings) | getPurchaseOrderNumber(): ?string | setPurchaseOrderNumber(?string purchaseOrderNumber): void |
| `reference` | `?string` | Optional | Additional reference number | getReference(): ?string | setReference(?string reference): void |
| `brandingThemeId` | `?string` | Optional | See BrandingThemes | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `status` | [`?string(Status17)`](../../doc/models/status-17.md) | Optional | See Purchase Order Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `sentToContact` | `?bool` | Optional | Boolean to set whether the purchase order should be marked as “sent”. This can be set only on purchase orders that have been approved or billed | getSentToContact(): ?bool | setSentToContact(?bool sentToContact): void |
| `deliveryAddress` | `?string` | Optional | The address the goods are to be delivered to | getDeliveryAddress(): ?string | setDeliveryAddress(?string deliveryAddress): void |
| `attentionTo` | `?string` | Optional | The person that the delivery is going to | getAttentionTo(): ?string | setAttentionTo(?string attentionTo): void |
| `telephone` | `?string` | Optional | The phone number for the person accepting the delivery | getTelephone(): ?string | setTelephone(?string telephone): void |
| `deliveryInstructions` | `?string` | Optional | A free text feild for instructions (500 characters max) | getDeliveryInstructions(): ?string | setDeliveryInstructions(?string deliveryInstructions): void |
| `expectedArrivalDate` | `?string` | Optional | The date the goods are expected to arrive. | getExpectedArrivalDate(): ?string | setExpectedArrivalDate(?string expectedArrivalDate): void |
| `purchaseOrderId` | `?string` | Optional | Xero generated unique identifier for purchase order | getPurchaseOrderId(): ?string | setPurchaseOrderId(?string purchaseOrderId): void |
| `currencyRate` | `?float` | Optional | The currency rate for a multicurrency purchase order. If no rate is specified, the XE.com day rate is used. | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `subTotal` | `?float` | Optional | Total of purchase order excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on purchase order | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of Purchase Order tax inclusive (i.e. SubTotal + TotalTax) | getTotal(): ?float | setTotal(?float total): void |
| `totalDiscount` | `?float` | Optional | Total of discounts applied on the purchase order line items | getTotalDiscount(): ?float | setTotalDiscount(?float totalDiscount): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if a purchase order has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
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
  "Date": "Date8",
  "DeliveryDate": "DeliveryDate2",
  "LineAmountTypes": "NoTax",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

