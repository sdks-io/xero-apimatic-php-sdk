
# Setup

Find out more here: [https://developer.xero.com/documentation/api-guides/conversions](https://developer.xero.com/documentation/api-guides/conversions)

*This model accepts additional fields of type array.*

## Structure

`Setup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `conversionDate` | [`?ConversionDate`](../../doc/models/conversion-date.md) | Optional | The date when the organisation starts using Xero | getConversionDate(): ?ConversionDate | setConversionDate(?ConversionDate conversionDate): void |
| `conversionBalances` | [`?(ConversionBalances[])`](../../doc/models/conversion-balances.md) | Optional | Balance supplied for each account that has a value as at the conversion date. | getConversionBalances(): ?array | setConversionBalances(?array conversionBalances): void |
| `accounts` | [`?(Account[])`](../../doc/models/account.md) | Optional | - | getAccounts(): ?array | setAccounts(?array accounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ConversionDate": {
    "Month": 106,
    "Year": 68,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ConversionBalances": [
    {
      "AccountCode": "AccountCode6",
      "Balance": 44.3,
      "BalanceDetails": [
        {
          "Balance": 162.9,
          "CurrencyCode": "CurrencyCode2",
          "CurrencyRate": 208.22,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Balance": 162.9,
          "CurrencyCode": "CurrencyCode2",
          "CurrencyRate": 208.22,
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
    },
    {
      "AccountCode": "AccountCode6",
      "Balance": 44.3,
      "BalanceDetails": [
        {
          "Balance": 162.9,
          "CurrencyCode": "CurrencyCode2",
          "CurrencyRate": 208.22,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Balance": 162.9,
          "CurrencyCode": "CurrencyCode2",
          "CurrencyRate": 208.22,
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
  ],
  "Accounts": [
    {
      "Code": "Code6",
      "Name": "Name6",
      "AccountID": "000025be-0000-0000-0000-000000000000",
      "Type": "BANK",
      "BankAccountNumber": "BankAccountNumber6",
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

