
# Task

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type array.*

## Structure

`Task`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `taskId` | `?string` | Optional | Identifier of the task. | getTaskId(): ?string | setTaskId(?string taskId): void |
| `name` | `?string` | Optional | Name of the task. | getName(): ?string | setName(?string name): void |
| `rate` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getRate(): ?Amount | setRate(?Amount rate): void |
| `chargeType` | [`?string(ChargeType)`](../../doc/models/charge-type.md) | Optional | Can be `TIME`, `FIXED` or `NON_CHARGEABLE`, defines how the task will be charged. Use `TIME` when you want to charge per hour and `FIXED` to charge as a fixed amount. If the task will not be charged use `NON_CHARGEABLE`. | getChargeType(): ?string | setChargeType(?string chargeType): void |
| `estimateMinutes` | `?int` | Optional | An estimated time to perform the task | getEstimateMinutes(): ?int | setEstimateMinutes(?int estimateMinutes): void |
| `projectId` | `?string` | Optional | Identifier of the project task belongs to. | getProjectId(): ?string | setProjectId(?string projectId): void |
| `totalMinutes` | `?int` | Optional | Total minutes which have been logged against the task. Logged by assigning a time entry to a task | getTotalMinutes(): ?int | setTotalMinutes(?int totalMinutes): void |
| `totalAmount` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getTotalAmount(): ?Amount | setTotalAmount(?Amount totalAmount): void |
| `minutesInvoiced` | `?int` | Optional | Minutes on this task which have been invoiced. | getMinutesInvoiced(): ?int | setMinutesInvoiced(?int minutesInvoiced): void |
| `minutesToBeInvoiced` | `?int` | Optional | Minutes on this task which have not been invoiced. | getMinutesToBeInvoiced(): ?int | setMinutesToBeInvoiced(?int minutesToBeInvoiced): void |
| `fixedMinutes` | `?int` | Optional | Minutes logged against this task if its charge type is `FIXED`. | getFixedMinutes(): ?int | setFixedMinutes(?int fixedMinutes): void |
| `nonChargeableMinutes` | `?int` | Optional | Minutes logged against this task if its charge type is `NON_CHARGEABLE`. | getNonChargeableMinutes(): ?int | setNonChargeableMinutes(?int nonChargeableMinutes): void |
| `amountToBeInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getAmountToBeInvoiced(): ?Amount | setAmountToBeInvoiced(?Amount amountToBeInvoiced): void |
| `amountInvoiced` | [`?Amount`](../../doc/models/amount.md) | Optional | - | getAmountInvoiced(): ?Amount | setAmountInvoiced(?Amount amountInvoiced): void |
| `status` | [`?string(Status22)`](../../doc/models/status-22.md) | Optional | Status of the task. When a task of ChargeType is `FIXED` and the rate amount is invoiced the status will be set to `INVOICED` and can't be modified. A task with ChargeType of `TIME` or `NON_CHARGEABLE` cannot have a status of `INVOICED`. A `LOCKED` state indicates that the task is currently changing state (for example being invoiced) and can't be modified. | getStatus(): ?string | setStatus(?string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "taskId": "000020d0-0000-0000-0000-000000000000",
  "name": "name4",
  "rate": {
    "currency": "ARS",
    "value": 34.42,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "chargeType": "TIME",
  "estimateMinutes": 178,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

