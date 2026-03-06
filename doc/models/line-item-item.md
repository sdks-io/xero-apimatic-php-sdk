
# Line Item Item

*This model accepts additional fields of type array.*

## Structure

`LineItemItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | User defined item code (max length = 30)<br><br>**Constraints**: *Maximum Length*: `30` | getCode(): ?string | setCode(?string code): void |
| `name` | `?string` | Optional | The name of the item (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` | getName(): ?string | setName(?string name): void |
| `itemId` | `?string` | Optional | The Xero identifier for an Item | getItemId(): ?string | setItemId(?string itemId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Code": "Code6",
  "Name": "Name6",
  "ItemID": "00002128-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

