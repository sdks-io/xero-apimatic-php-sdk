
# Journal

Find out more here: [http://developer.xero.com/documentation/api/journals/](http://developer.xero.com/documentation/api/journals/)

*This model accepts additional fields of type array.*

## Structure

`Journal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `journalId` | `?string` | Optional | Xero identifier | getJournalId(): ?string | setJournalId(?string journalId): void |
| `journalDate` | `?string` | Optional | Date the journal was posted | getJournalDate(): ?string | setJournalDate(?string journalDate): void |
| `journalNumber` | `?int` | Optional | Xero generated journal number | getJournalNumber(): ?int | setJournalNumber(?int journalNumber): void |
| `createdDateUtc` | `?string` | Optional | Created date UTC format | getCreatedDateUtc(): ?string | setCreatedDateUtc(?string createdDateUtc): void |
| `reference` | `?string` | Optional | reference field for additional indetifying information | getReference(): ?string | setReference(?string reference): void |
| `sourceId` | `?string` | Optional | The identifier for the source transaction (e.g. InvoiceID) | getSourceId(): ?string | setSourceId(?string sourceId): void |
| `sourceType` | [`?string(SourceType)`](../../doc/models/source-type.md) | Optional | The journal source type. The type of transaction that created the journal | getSourceType(): ?string | setSourceType(?string sourceType): void |
| `journalLines` | [`?(JournalLine[])`](../../doc/models/journal-line.md) | Optional | See JournalLines | getJournalLines(): ?array | setJournalLines(?array journalLines): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "JournalID": "000011e8-0000-0000-0000-000000000000",
  "JournalDate": "JournalDate4",
  "JournalNumber": 38,
  "Reference": "Reference2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

