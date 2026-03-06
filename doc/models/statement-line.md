
# Statement Line

the lines details for a statement

*This model accepts additional fields of type array.*

## Structure

`StatementLine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `postedDate` | `?DateTime` | Optional | The date that the transaction was processed or cleared as seen in internet banking ISO-8601 YYYY-MM-DD | getPostedDate(): ?\DateTime | setPostedDate(?\DateTime postedDate): void |
| `description` | `?string` | Optional | Transaction description | getDescription(): ?string | setDescription(?string description): void |
| `amount` | `?float` | Optional | Transaction amount | getAmount(): ?float | setAmount(?float amount): void |
| `creditDebitIndicator` | [`?string(CreditDebitIndicator)`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. | getCreditDebitIndicator(): ?string | setCreditDebitIndicator(?string creditDebitIndicator): void |
| `transactionId` | `?string` | Optional | Financial institute's internal transaction identifier. If provided this field is factored into duplicate detection. | getTransactionId(): ?string | setTransactionId(?string transactionId): void |
| `payeeName` | `?string` | Optional | Typically the merchant or payee name | getPayeeName(): ?string | setPayeeName(?string payeeName): void |
| `reference` | `?string` | Optional | Optional field to enhance the Description | getReference(): ?string | setReference(?string reference): void |
| `chequeNumber` | `?string` | Optional | The cheque/check number | getChequeNumber(): ?string | setChequeNumber(?string chequeNumber): void |
| `transactionType` | `?string` | Optional | Descriptive transaction type | getTransactionType(): ?string | setTransactionType(?string transactionType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "postedDate": "2018-06-10",
  "description": "Description for statement line 2",
  "amount": 5.0,
  "transactionId": "transaction-id-2",
  "payeeName": "Payee name for statement line 2",
  "reference": "Reference for statement line 2",
  "chequeNumber": "021",
  "transactionType": "Refund",
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

