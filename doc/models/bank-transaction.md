
# Bank Transaction

Find out more here: [http://developer.xero.com/documentation/api/banktransactions/](http://developer.xero.com/documentation/api/banktransactions/)

*This model accepts additional fields of type array.*

## Structure

`BankTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`string(Type)`](../../doc/models/type.md) | Required | See Bank Transaction Types | getType(): string | setType(string type): void |
| `contact` | [`?Contact`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) | getContact(): ?Contact | setContact(?Contact contact): void |
| `lineItems` | [`LineItem[]`](../../doc/models/line-item.md) | Required | See LineItems | getLineItems(): array | setLineItems(array lineItems): void |
| `bankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) | getBankAccount(): Account | setBankAccount(Account bankAccount): void |
| `isReconciled` | `?bool` | Optional | Boolean to show if transaction is reconciled | getIsReconciled(): ?bool | setIsReconciled(?bool isReconciled): void |
| `date` | `?string` | Optional | Date of transaction – YYYY-MM-DD | getDate(): ?string | setDate(?string date): void |
| `reference` | `?string` | Optional | Reference for the transaction. Only supported for SPEND and RECEIVE transactions. | getReference(): ?string | setReference(?string reference): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `currencyRate` | `?float` | Optional | Exchange rate to base currency when money is spent or received. e.g.0.7500 Only used for bank transactions in non base currency. If this isn’t specified for non base currency accounts then either the user-defined rate (preference) or the XE.com day rate will be used. Setting currency is only supported on overpayments. | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `url` | `?string` | Optional | URL link to a source document – shown as “Go to App Name” | getUrl(): ?string | setUrl(?string url): void |
| `status` | [`?string(Status2)`](../../doc/models/status-2.md) | Optional | See Bank Transaction Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `subTotal` | `?float` | Optional | Total of bank transaction excluding taxes | getSubTotal(): ?float | setSubTotal(?float subTotal): void |
| `totalTax` | `?float` | Optional | Total tax on bank transaction | getTotalTax(): ?float | setTotalTax(?float totalTax): void |
| `total` | `?float` | Optional | Total of bank transaction tax inclusive | getTotal(): ?float | setTotal(?float total): void |
| `bankTransactionId` | `?string` | Optional | Xero generated unique identifier for bank transaction | getBankTransactionId(): ?string | setBankTransactionId(?string bankTransactionId): void |
| `prepaymentId` | `?string` | Optional | Xero generated unique identifier for a Prepayment. This will be returned on BankTransactions with a Type of SPEND-PREPAYMENT or RECEIVE-PREPAYMENT | getPrepaymentId(): ?string | setPrepaymentId(?string prepaymentId): void |
| `overpaymentId` | `?string` | Optional | Xero generated unique identifier for an Overpayment. This will be returned on BankTransactions with a Type of SPEND-OVERPAYMENT or RECEIVE-OVERPAYMENT | getOverpaymentId(): ?string | setOverpaymentId(?string overpaymentId): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `hasAttachments` | `?bool` | Optional | Boolean to indicate if a bank transaction has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Type": "RECEIVE-TRANSFER",
  "LineItems": [
    {
      "LineItemID": "00000000-0000-0000-0000-000000000000",
      "AccountID": "00000000-0000-0000-0000-000000000000",
      "RepeatingInvoiceID": "00000000-0000-0000-0000-000000000000",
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
  "BankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "OVERHEADS",
    "BankAccountNumber": "BankAccountNumber2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "BankTransactionID": "00000000-0000-0000-0000-000000000000",
  "PrepaymentID": "00000000-0000-0000-0000-000000000000",
  "OverpaymentID": "00000000-0000-0000-0000-000000000000",
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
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
  "IsReconciled": false,
  "Date": "Date2",
  "Reference": "Reference6",
  "CurrencyCode": "CUC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

