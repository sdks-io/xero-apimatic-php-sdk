
# Batch Payments

*This model accepts additional fields of type array.*

## Structure

`BatchPayments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `batchPayments` | [`?(BatchPayment[])`](../../doc/models/batch-payment.md) | Optional | - | getBatchPayments(): ?array | setBatchPayments(?array batchPayments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "BatchPayments": [
    {
      "Account": {
        "Code": "Code8",
        "Name": "Name8",
        "AccountID": "00002304-0000-0000-0000-000000000000",
        "Type": "CURRLIAB",
        "BankAccountNumber": "BankAccountNumber8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Reference": "Reference6",
      "Particulars": "Particulars2",
      "Code": "Code2",
      "Details": "Details6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

