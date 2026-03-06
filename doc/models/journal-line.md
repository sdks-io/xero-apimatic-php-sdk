
# Journal Line

Find out more here: [https://developer.xero.com/documentation/api/journals#JournalLines](https://developer.xero.com/documentation/api/journals#JournalLines)

*This model accepts additional fields of type array.*

## Structure

`JournalLine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `journalLineId` | `?string` | Optional | Xero identifier for Journal | getJournalLineId(): ?string | setJournalLineId(?string journalLineId): void |
| `accountId` | `?string` | Optional | See Accounts | getAccountId(): ?string | setAccountId(?string accountId): void |
| `accountCode` | `?string` | Optional | See Accounts | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Optional | See Account Types | getAccountType(): ?string | setAccountType(?string accountType): void |
| `accountName` | `?string` | Optional | See AccountCodes | getAccountName(): ?string | setAccountName(?string accountName): void |
| `description` | `?string` | Optional | The description from the source transaction line item. Only returned if populated. | getDescription(): ?string | setDescription(?string description): void |
| `netAmount` | `?float` | Optional | Net amount of journal line. This will be a positive value for a debit and negative for a credit | getNetAmount(): ?float | setNetAmount(?float netAmount): void |
| `grossAmount` | `?float` | Optional | Gross amount of journal line (NetAmount + TaxAmount). | getGrossAmount(): ?float | setGrossAmount(?float grossAmount): void |
| `taxAmount` | `?float` | Optional | Total tax on a journal line | getTaxAmount(): ?float | setTaxAmount(?float taxAmount): void |
| `taxType` | `?string` | Optional | The tax type from taxRates | getTaxType(): ?string | setTaxType(?string taxType): void |
| `taxName` | `?string` | Optional | see TaxRates | getTaxName(): ?string | setTaxName(?string taxName): void |
| `trackingCategories` | [`?(TrackingCategory[])`](../../doc/models/tracking-category.md) | Optional | Optional Tracking Category – see Tracking. Any JournalLine can have a maximum of 2 <TrackingCategory> elements. | getTrackingCategories(): ?array | setTrackingCategories(?array trackingCategories): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "JournalLineID": "7be9db36-3598-4755-ba5c-c2dbc8c4a7a2",
  "AccountID": "ceef66a5-a545-413b-9312-78a53caadbc4",
  "AccountCode": "090",
  "AccountName": "Checking Account",
  "Description": "My business checking account",
  "NetAmount": 4130.98,
  "GrossAmount": 4130.98,
  "TaxAmount": 0,
  "TaxName": "Tax Exempt",
  "AccountType": "TERMLIAB",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

