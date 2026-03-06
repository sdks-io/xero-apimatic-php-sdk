
# Quote

Find out more here: [http://developer.xero.com/documentation/api/Quotes/](http://developer.xero.com/documentation/api/Quotes/)

*This model accepts additional fields of type array.*

## Structure

`Quote`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `quoteId` | `?string` | Optional | QuoteID GUID is automatically generated and is returned after create or GET. | getQuoteId(): ?string | setQuoteId(?string quoteId): void |
| `quoteNumber` | `?string` | Optional | Unique alpha numeric code identifying a quote (Max Length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getQuoteNumber(): ?string | setQuoteNumber(?string quoteNumber): void |
| `reference` | `?string` | Optional | Additional reference number<br><br>**Constraints**: *Maximum Length*: `4000` | getReference(): ?string | setReference(?string reference): void |
| `terms` | `?string` | Optional | Terms of the quote<br><br>**Constraints**: *Maximum Length*: `4000` | getTerms(): ?string | setTerms(?string terms): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `lineItems` | [`?(LineItem[])`](../../doc/models/line-item.md) | Optional | See LineItems | getLineItems(): ?array | setLineItems(?array lineItems): void |
| `date` | `?string` | Optional | Date quote was issued – YYYY-MM-DD. If the Date element is not specified it will default to the current date based on the timezone setting of the organisation | getDate(): ?string | setDate(?string date): void |
| `dateString` | `?string` | Optional | Date the quote was issued (YYYY-MM-DD) | getDateString(): ?string | setDateString(?string dateString): void |
| `expiryDate` | `?string` | Optional | Date the quote expires – YYYY-MM-DD. | getExpiryDate(): ?string | setExpiryDate(?string expiryDate): void |
| `expiryDateString` | `?string` | Optional | Date the quote expires – YYYY-MM-DD. | getExpiryDateString(): ?string | setExpiryDateString(?string expiryDateString): void |
| `status` | [`?string(QuoteStatusCodes)`](../../doc/models/quote-status-codes.md) | Optional | The status of the quote. | getStatus(): ?string | setStatus(?string status): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `currencyRate` | `?float` | Optional | The currency rate for a multicurrency quote | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `subTotal` | `?float` | Optional | Total of quote excluding taxes. | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on quote | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of Quote tax inclusive (i.e. SubTotal + TotalTax). This will be ignored if it doesn’t equal the sum of the LineAmounts | getTotal(): ?float | setTotal(?float total): void |
| `totalDiscount` | `?float` | Optional | Total of discounts applied on the quote line items | getTotalDiscount(): ?float | setTotalDiscount(?float totalDiscount): void |
| `title` | `?string` | Optional | Title text for the quote<br><br>**Constraints**: *Maximum Length*: `100` | getTitle(): ?string | setTitle(?string title): void |
| `summary` | `?string` | Optional | Summary text for the quote<br><br>**Constraints**: *Maximum Length*: `3000` | getSummary(): ?string | setSummary(?string summary): void |
| `brandingThemeId` | `?string` | Optional | See BrandingThemes | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `lineAmountTypes` | [`?string(QuoteLineAmountTypes)`](../../doc/models/quote-line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "QuoteID": "00000706-0000-0000-0000-000000000000",
  "QuoteNumber": "QuoteNumber4",
  "Reference": "Reference8",
  "Terms": "Terms2",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

