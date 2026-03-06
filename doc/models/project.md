
# Project

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type array.*

## Structure

`Project`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `projectId` | `?string` | Optional | Identifier of the project. | getProjectId(): ?string | setProjectId(?string projectId): void |
| `contactId` | `?string` | Optional | Identifier of the contact this project was created for.<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts)<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts) | getContactId(): ?string | setContactId(?string contactId): void |
| `name` | `string` | Required | Name of the project. | getName(): string | setName(string name): void |
| `currencyCode` | [`?string(CurrencyCode1)`](../../doc/models/currency-code-1.md) | Optional | 3 letter alpha code for the ISO-4217 currency code, e.g. USD, AUD. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `minutesLogged` | `?int` | Optional | A total of minutes logged against all tasks on the Project. | getMinutesLogged(): ?int | setMinutesLogged(?int minutesLogged): void |
| `totalTaskAmount` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTotalTaskAmount(): ?Amount | setTotalTaskAmount(?Amount totalTaskAmount): void |
| `totalExpenseAmount` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTotalExpenseAmount(): ?Amount | setTotalExpenseAmount(?Amount totalExpenseAmount): void |
| `estimateAmount` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getEstimateAmount(): ?Amount | setEstimateAmount(?Amount estimateAmount): void |
| `minutesToBeInvoiced` | `?int` | Optional | Minutes which have not been invoiced across all chargeable tasks in the project. | getMinutesToBeInvoiced(): ?int | setMinutesToBeInvoiced(?int minutesToBeInvoiced): void |
| `taskAmountToBeInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTaskAmountToBeInvoiced(): ?Amount | setTaskAmountToBeInvoiced(?Amount taskAmountToBeInvoiced): void |
| `taskAmountInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTaskAmountInvoiced(): ?Amount | setTaskAmountInvoiced(?Amount taskAmountInvoiced): void |
| `expenseAmountToBeInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getExpenseAmountToBeInvoiced(): ?Amount | setExpenseAmountToBeInvoiced(?Amount expenseAmountToBeInvoiced): void |
| `expenseAmountInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getExpenseAmountInvoiced(): ?Amount | setExpenseAmountInvoiced(?Amount expenseAmountInvoiced): void |
| `projectAmountInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getProjectAmountInvoiced(): ?Amount | setProjectAmountInvoiced(?Amount projectAmountInvoiced): void |
| `deposit` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getDeposit(): ?Amount | setDeposit(?Amount deposit): void |
| `depositApplied` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getDepositApplied(): ?Amount | setDepositApplied(?Amount depositApplied): void |
| `creditNoteAmount` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getCreditNoteAmount(): ?Amount | setCreditNoteAmount(?Amount creditNoteAmount): void |
| `deadlineUtc` | `?DateTime` | Optional | Deadline for the project. UTC Date Time in ISO-8601 format. | getDeadlineUtc(): ?\DateTime | setDeadlineUtc(?\DateTime deadlineUtc): void |
| `totalInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTotalInvoiced(): ?Amount | setTotalInvoiced(?Amount totalInvoiced): void |
| `totalToBeInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTotalToBeInvoiced(): ?Amount | setTotalToBeInvoiced(?Amount totalToBeInvoiced): void |
| `estimate` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getEstimate(): ?Amount | setEstimate(?Amount estimate): void |
| `status` | [`?string(ProjectStatus)`](../../doc/models/project-status.md) | Optional | Status for project | getStatus(): ?string | setStatus(?string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "projectId": "254553fa-2be8-4991-bd5e-70a97ea12ef8",
  "contactId": "01234567-89ab-cdef-0123-456789abcdef",
  "name": "New Kitchen",
  "currencyCode": "AUD",
  "minutesLogged": 0,
  "minutesToBeInvoiced": 0,
  "deadlineUtc": "12/10/2019 12:59:59",
  "status": "INPROGRESS",
  "totalTaskAmount": {
    "currency": "ERN",
    "value": 5.52,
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

