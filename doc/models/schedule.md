
# Schedule

Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)

*This model accepts additional fields of type array.*

## Structure

`Schedule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `period` | `?int` | Optional | Integer used with the unit e.g. 1 (every 1 week), 2 (every 2 months) | getPeriod(): ?int | setPeriod(?int period): void |
| `unit` | [`?string(Unit)`](../../doc/models/unit.md) | Optional | One of the following - WEEKLY or MONTHLY | getUnit(): ?string | setUnit(?string unit): void |
| `dueDate` | `?int` | Optional | Integer used with due date type e.g 20 (of following month), 31 (of current month) | getDueDate(): ?int | setDueDate(?int dueDate): void |
| `dueDateType` | [`?string(DueDateType)`](../../doc/models/due-date-type.md) | Optional | the payment terms | getDueDateType(): ?string | setDueDateType(?string dueDateType): void |
| `startDate` | `?string` | Optional | Date the first invoice of the current version of the repeating schedule was generated (changes when repeating invoice is edited) | getStartDate(): ?string | setStartDate(?string startDate): void |
| `nextScheduledDate` | `?string` | Optional | The calendar date of the next invoice in the schedule to be generated | getNextScheduledDate(): ?string | setNextScheduledDate(?string nextScheduledDate): void |
| `endDate` | `?string` | Optional | Invoice end date – only returned if the template has an end date set | getEndDate(): ?string | setEndDate(?string endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Period": 232,
  "Unit": "WEEKLY",
  "DueDate": 188,
  "DueDateType": "OFCURRENTMONTH",
  "StartDate": "StartDate8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

