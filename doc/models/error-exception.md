
# Error Exception

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type array.*

## Structure

`ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorNumber` | `?int` | Optional | Exception number | getErrorNumber(): ?int | setErrorNumber(?int errorNumber): void |
| `type` | `?string` | Optional | Exception type | getType(): ?string | setType(?string type): void |
| `message` | `?string` | Optional | Exception message | getMessage(): ?string | setMessage(?string message): void |
| `elements` | [`?(Element[])`](../../doc/models/element.md) | Optional | Array of Elements of validation Errors | getElements(): ?array | setElements(?array elements): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ErrorNumber": 202,
  "Type": "Type4",
  "Message": "Message0",
  "Elements": [
    {
      "ValidationErrors": [
        {
          "Message": "Message8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "BatchPaymentID": "00001e62-0000-0000-0000-000000000000",
      "BankTransactionID": "00001d76-0000-0000-0000-000000000000",
      "CreditNoteID": "00000ee4-0000-0000-0000-000000000000",
      "ContactID": "00001ef8-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ValidationErrors": [
        {
          "Message": "Message8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "BatchPaymentID": "00001e62-0000-0000-0000-000000000000",
      "BankTransactionID": "00001d76-0000-0000-0000-000000000000",
      "CreditNoteID": "00000ee4-0000-0000-0000-000000000000",
      "ContactID": "00001ef8-0000-0000-0000-000000000000",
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

