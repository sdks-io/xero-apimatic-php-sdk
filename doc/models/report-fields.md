
# Report Fields

*This model accepts additional fields of type array.*

## Structure

`ReportFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fieldId` | `?string` | Optional | - | getFieldId(): ?string | setFieldId(?string fieldId): void |
| `description` | `?string` | Optional | - | getDescription(): ?string | setDescription(?string description): void |
| `value` | `?string` | Optional | - | getValue(): ?string | setValue(?string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "FieldID": "FieldID4",
  "Description": "Description0",
  "Value": "Value4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

