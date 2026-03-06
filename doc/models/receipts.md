
# Receipts

*This model accepts additional fields of type array.*

## Structure

`Receipts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `receipts` | [`?(Receipt[])`](../../doc/models/receipt.md) | Optional | - | getReceipts(): ?array | setReceipts(?array receipts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Receipts": [
    {
      "Date": "Date2",
      "Contact": {
        "ContactID": "000004b2-0000-0000-0000-000000000000",
        "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
        "ContactNumber": "ContactNumber6",
        "AccountNumber": "AccountNumber2",
        "ContactStatus": "ARCHIVED",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "LineItems": [
        {
          "LineItemID": "0000087e-0000-0000-0000-000000000000",
          "Description": "Description0",
          "Quantity": 154.72,
          "UnitAmount": 81.12,
          "ItemCode": "ItemCode6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "LineItemID": "0000087e-0000-0000-0000-000000000000",
          "Description": "Description0",
          "Quantity": 154.72,
          "UnitAmount": 81.12,
          "ItemCode": "ItemCode6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "User": {
        "UserID": "00000970-0000-0000-0000-000000000000",
        "EmailAddress": "EmailAddress2",
        "FirstName": "FirstName8",
        "LastName": "LastName2",
        "UpdatedDateUTC": "UpdatedDateUTC2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Reference": "Reference6",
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

