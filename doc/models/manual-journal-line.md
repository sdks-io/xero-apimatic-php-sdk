
# Manual Journal Line

Find out more here: [http://developer.xero.com/documentation/api/manual-journals/](http://developer.xero.com/documentation/api/manual-journals/)

*This model accepts additional fields of type array.*

## Structure

`ManualJournalLine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lineAmount` | `?float` | Optional | total for line. Debits are positive, credits are negative value | getLineAmount(): ?float | setLineAmount(?float lineAmount): void |
| `accountCode` | `?string` | Optional | See Accounts | getAccountCode(): ?string | setAccountCode(?string accountCode): void |
| `accountId` | `?string` | Optional | See Accounts | getAccountId(): ?string | setAccountId(?string accountId): void |
| `description` | `?string` | Optional | Description for journal line | getDescription(): ?string | setDescription(?string description): void |
| `taxType` | `?string` | Optional | The tax type from TaxRates | getTaxType(): ?string | setTaxType(?string taxType): void |
| `tracking` | [`?(TrackingCategory[])`](../../doc/models/tracking-category.md) | Optional | Optional Tracking Category – see Tracking. Any JournalLine can have a maximum of 2 <TrackingCategory> elements. | getTracking(): ?array | setTracking(?array tracking): void |
| `taxAmount` | `?float` | Optional | The calculated tax amount based on the TaxType and LineAmount | getTaxAmount(): ?float | setTaxAmount(?float taxAmount): void |
| `isBlank` | `?bool` | Optional | is the line blank | getIsBlank(): ?bool | setIsBlank(?bool isBlank): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "LineAmount": -2569.0,
  "AccountCode": "720",
  "Description": "Coded incorrectly Office Equipment should be Computer Equipment",
  "TaxAmount": 0,
  "IsBlank": false,
  "AccountID": "0000234c-0000-0000-0000-000000000000",
  "TaxType": "TaxType4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

