
# Bank Transfer

Find out more here: [http://developer.xero.com/documentation/api/bank-transfers/](http://developer.xero.com/documentation/api/bank-transfers/)

*This model accepts additional fields of type array.*

## Structure

`BankTransfer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fromBankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) | getFromBankAccount(): Account | setFromBankAccount(Account fromBankAccount): void |
| `toBankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) | getToBankAccount(): Account | setToBankAccount(Account toBankAccount): void |
| `amount` | `float` | Required | amount of the transaction | getAmount(): float | setAmount(float amount): void |
| `date` | `?string` | Optional | The date of the Transfer YYYY-MM-DD | getDate(): ?string | setDate(?string date): void |
| `bankTransferId` | `?string` | Optional | The identifier of the Bank Transfer | getBankTransferId(): ?string | setBankTransferId(?string bankTransferId): void |
| `currencyRate` | `?float` | Optional | The currency rate | getCurrencyRate(): ?float | setCurrencyRate(?float currencyRate): void |
| `fromBankTransactionId` | `?string` | Optional | The Bank Transaction ID for the source account | getFromBankTransactionId(): ?string | setFromBankTransactionId(?string fromBankTransactionId): void |
| `toBankTransactionId` | `?string` | Optional | The Bank Transaction ID for the destination account | getToBankTransactionId(): ?string | setToBankTransactionId(?string toBankTransactionId): void |
| `fromIsReconciled` | `?bool` | Optional | The Bank Transaction boolean to show if it is reconciled for the source account<br><br>**Default**: `false` | getFromIsReconciled(): ?bool | setFromIsReconciled(?bool fromIsReconciled): void |
| `toIsReconciled` | `?bool` | Optional | The Bank Transaction boolean to show if it is reconciled for the destination account<br><br>**Default**: `false` | getToIsReconciled(): ?bool | setToIsReconciled(?bool toIsReconciled): void |
| `reference` | `?string` | Optional | Reference for the transactions. | getReference(): ?string | setReference(?string reference): void |
| `hasAttachments` | `?bool` | Optional | Boolean to indicate if a Bank Transfer has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `createdDateUtc` | `?string` | Optional | UTC timestamp of creation date of bank transfer | getCreatedDateUtc(): ?string | setCreatedDateUtc(?string createdDateUtc): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "FromBankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "INVENTORY",
    "BankAccountNumber": "BankAccountNumber8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ToBankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "CURRLIAB",
    "BankAccountNumber": "BankAccountNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Amount": 54.22,
  "FromIsReconciled": false,
  "ToIsReconciled": false,
  "HasAttachments": false,
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "Date": "Date8",
  "BankTransferID": "00001308-0000-0000-0000-000000000000",
  "CurrencyRate": 221.92,
  "FromBankTransactionID": "0000190e-0000-0000-0000-000000000000",
  "ToBankTransactionID": "00001832-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

