
# Line Item

Find out more here: [https://developer.xero.com/documentation/api/invoices#post](https://developer.xero.com/documentation/api/invoices#post)

*This model accepts additional fields of type array.*

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lineItemId` | `?string` | Optional | LineItem unique ID | getLineItemId(): ?string | setLineItemId(?string lineItemId): void |
| `description` | `?string` | Optional | Description needs to be at least 1 char long. A line item with just a description (i.e no unit amount or quantity) can be created by specifying just a <Description> element that contains at least 1 character | getDescription(): ?string | setDescription(?string description): void |
| `quantity` | `?float` | Optional | LineItem Quantity | getQuantity(): ?float | setQuantity(?float quantity): void |
| `unitAmount` | `?float` | Optional | LineItem Unit Amount | getUnitAmount(): ?float | setUnitAmount(?float unitAmount): void |
| `itemCode` | `?string` | Optional | See Items | getItemCode(): ?string | setItemCode(?string itemCode): void |
| `accountCode` | `?string` | Optional | See Accounts | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `accountId` | `?string` | Optional | The associated account ID related to this line item | getAccountId(): ?string | setAccountId(?string accountId): void |
| `taxType` | `?string` | Optional | The tax type from TaxRates | getTaxType(): ?string | setTaxType(?string taxType): void |
| `taxAmount` | `?float` | Optional | The tax amount is auto calculated as a percentage of the line amount (see below) based on the tax rate. This value can be overriden if the calculated <TaxAmount> is not correct. | getTaxAmount(): ?float | setTaxAmount(?float taxAmount): void |
| `item` | [`?LineItemItem`](../../doc/models/line-item-item.md) | Optional | - | getItem(): ?LineItemItem | setItem(?LineItemItem item): void |
| `lineAmount` | `?float` | Optional | If you wish to omit either the Quantity or UnitAmount you can provide a LineAmount and Xero will calculate the missing amount for you. The line amount reflects the discounted price if either a DiscountRate or DiscountAmount has been used i.e. LineAmount = Quantity * Unit Amount * ((100 - DiscountRate)/100) or LineAmount = (Quantity * UnitAmount) - DiscountAmount | getLineAmount(): ?float | setLineAmount(?float lineAmount): void |
| `tracking` | [`?(LineItemTracking[])`](../../doc/models/line-item-tracking.md) | Optional | Optional Tracking Category – see Tracking.  Any LineItem can have a  maximum of 2 <TrackingCategory> elements. | getTracking(): ?array | setTracking(?array tracking): void |
| `discountRate` | `?float` | Optional | Percentage discount being applied to a line item (only supported on  ACCREC invoices – ACC PAY invoices and credit notes in Xero do not support discounts | getDiscountRate(): ?float | setDiscountRate(?float discountRate): void |
| `discountAmount` | `?float` | Optional | Discount amount being applied to a line item. Only supported on ACCREC invoices and quotes. ACCPAY invoices and credit notes in Xero do not support discounts. | getDiscountAmount(): ?float | setDiscountAmount(?float discountAmount): void |
| `repeatingInvoiceId` | `?string` | Optional | The Xero identifier for a Repeating Invoice | getRepeatingInvoiceId(): ?string | setRepeatingInvoiceId(?string repeatingInvoiceId): void |
| `taxability` | [`?string(Taxability)`](../../doc/models/taxability.md) | Optional | The type of taxability | getTaxability(): ?string | setTaxability(?string taxability): void |
| `salesTaxCodeId` | `?float` | Optional | The ID of the sales tax code | getSalesTaxCodeId(): ?float | setSalesTaxCodeId(?float salesTaxCodeId): void |
| `taxBreakdown` | [`?(TaxBreakdownComponent[])`](../../doc/models/tax-breakdown-component.md) | Optional | An array of tax components defined for this line item | getTaxBreakdown(): ?array | setTaxBreakdown(?array taxBreakdown): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "LineItemID": "00000000-0000-0000-0000-000000000000",
  "AccountID": "00000000-0000-0000-0000-000000000000",
  "RepeatingInvoiceID": "00000000-0000-0000-0000-000000000000",
  "Description": "Description0",
  "Quantity": 143.52,
  "UnitAmount": 69.92,
  "ItemCode": "ItemCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

