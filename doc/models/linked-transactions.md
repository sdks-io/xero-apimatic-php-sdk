
# Linked Transactions

*This model accepts additional fields of type array.*

## Structure

`LinkedTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `linkedTransactions` | [`?(LinkedTransaction[])`](../../doc/models/linked-transaction.md) | Optional | - | getLinkedTransactions(): ?array | setLinkedTransactions(?array linkedTransactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "LinkedTransactions": [
    {
      "SourceTransactionID": "00001c84-0000-0000-0000-000000000000",
      "SourceLineItemID": "0000017e-0000-0000-0000-000000000000",
      "ContactID": "00001a8c-0000-0000-0000-000000000000",
      "TargetTransactionID": "0000134a-0000-0000-0000-000000000000",
      "TargetLineItemID": "00000906-0000-0000-0000-000000000000",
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

