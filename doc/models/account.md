
# Account

Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)

*This model accepts additional fields of type array.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | Customer defined alpha numeric account code e.g 200 or SALES (max length = 10) | getCode(): ?string | setCode(?string code): void |
| `name` | `?string` | Optional | Name of account (max length = 150)<br><br>**Constraints**: *Maximum Length*: `150` | getName(): ?string | setName(?string name): void |
| `accountId` | `?string` | Optional | The Xero identifier for an account – specified as a string following  the endpoint name   e.g. /297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getAccountId(): ?string | setAccountId(?string accountId): void |
| `type` | [`?string(AccountType)`](../../doc/models/account-type.md) | Optional | See Account Types | getType(): ?string | setType(?string type): void |
| `bankAccountNumber` | `?string` | Optional | For bank accounts only (Account Type BANK) | getBankAccountNumber(): ?string | setBankAccountNumber(?string bankAccountNumber): void |
| `status` | [`?string(Status)`](../../doc/models/status.md) | Optional | Accounts with a status of ACTIVE can be updated to ARCHIVED. See Account Status Codes | getStatus(): ?string | setStatus(?string status): void |
| `description` | `?string` | Optional | Description of the Account. Valid for all types of accounts except bank accounts (max length = 4000) | getDescription(): ?string | setDescription(?string description): void |
| `bankAccountType` | [`?string(BankAccountType)`](../../doc/models/bank-account-type.md) | Optional | For bank accounts only. See Bank Account types | getBankAccountType(): ?string | setBankAccountType(?string bankAccountType): void |
| `currencyCode` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `taxType` | `?string` | Optional | The tax type from taxRates | getTaxType(): ?string | setTaxType(?string taxType): void |
| `enablePaymentsToAccount` | `?bool` | Optional | Boolean – describes whether account can have payments applied to it | getEnablePaymentsToAccount(): ?bool | setEnablePaymentsToAccount(?bool enablePaymentsToAccount): void |
| `showInExpenseClaims` | `?bool` | Optional | Boolean – describes whether account code is available for use with expense claims | getShowInExpenseClaims(): ?bool | setShowInExpenseClaims(?bool showInExpenseClaims): void |
| `class` | [`?string(MClass)`](../../doc/models/m-class.md) | Optional | See Account Class Types | getClass(): ?string | setClass(?string class): void |
| `systemAccount` | [`?string(SystemAccount)`](../../doc/models/system-account.md) | Optional | If this is a system account then this element is returned. See System Account types. Note that non-system accounts may have this element set as either “” or null. | getSystemAccount(): ?string | setSystemAccount(?string systemAccount): void |
| `reportingCode` | `?string` | Optional | Shown if set | getReportingCode(): ?string | setReportingCode(?string reportingCode): void |
| `reportingCodeName` | `?string` | Optional | Shown if set | getReportingCodeName(): ?string | setReportingCodeName(?string reportingCodeName): void |
| `hasAttachments` | `?bool` | Optional | boolean to indicate if an account has an attachment (read only)<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `updatedDateUtc` | `?string` | Optional | Last modified date UTC format | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `addToWatchlist` | `?bool` | Optional | Boolean – describes whether the account is shown in the watchlist widget on the dashboard | getAddToWatchlist(): ?bool | setAddToWatchlist(?bool addToWatchlist): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Code": "4400",
  "Name": "Food Sales",
  "AccountID": "00000000-0000-0000-0000-000000000000",
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "Type": "CURRLIAB",
  "BankAccountNumber": "BankAccountNumber8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

