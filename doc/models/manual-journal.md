
# Manual Journal

Find out more here: [http://developer.xero.com/documentation/api/manual-journals/](http://developer.xero.com/documentation/api/manual-journals/)

*This model accepts additional fields of type array.*

## Structure

`ManualJournal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `narration` | `string` | Required | Description of journal being posted | getNarration(): string | setNarration(string narration): void |
| `journalLines` | [`?(ManualJournalLine[])`](../../doc/models/manual-journal-line.md) | Optional | See JournalLines | getJournalLines(): ?array | setJournalLines(?array journalLines): void |
| `date` | `?string` | Optional | Date journal was posted – YYYY-MM-DD | getDate(): ?string | setDate(?string date): void |
| `lineAmountTypes` | [`?string(LineAmountTypes)`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types | getLineAmountTypes(): ?string | setLineAmountTypes(?string lineAmountTypes): void |
| `status` | [`?string(Status15)`](../../doc/models/status-15.md) | Optional | See Manual Journal Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `url` | `?string` | Optional | Url link to a source document – shown as “Go to [appName]” in the Xero app | getUrl(): ?string | setUrl(?string url): void |
| `showOnCashBasisReports` | `?bool` | Optional | Boolean – default is true if not specified | getShowOnCashBasisReports(): ?bool | setShowOnCashBasisReports(?bool showOnCashBasisReports): void |
| `hasAttachments` | `?bool` | Optional | Boolean to indicate if a manual journal has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `manualJournalId` | `?string` | Optional | The Xero identifier for a Manual Journal | getManualJournalId(): ?string | setManualJournalId(?string manualJournalId): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `warnings` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API | getWarnings(): ?array | setWarnings(?array warnings): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Narration": "Narration4",
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "StatusAttributeString": "ERROR",
  "JournalLines": [
    {
      "LineAmount": 127.64,
      "AccountCode": "AccountCode2",
      "AccountID": "000025e8-0000-0000-0000-000000000000",
      "Description": "Description2",
      "TaxType": "TaxType2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "Date": "Date4",
  "LineAmountTypes": "NoTax",
  "Status": "ARCHIVED",
  "Url": "Url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

