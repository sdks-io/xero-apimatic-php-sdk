
# Field Validation Errors Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type array.*

## Structure

`FieldValidationErrorsElement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fieldName` | `?string` | Optional | The field name of the erroneous field | getFieldName(): ?string | setFieldName(?string fieldName): void |
| `valueProvided` | `?string` | Optional | The provided value | getValueProvided(): ?string | setValueProvided(?string valueProvided): void |
| `localisedMessage` | `?string` | Optional | Explanation of the field validation error | getLocalisedMessage(): ?string | setLocalisedMessage(?string localisedMessage): void |
| `type` | `?string` | Optional | Internal type of the field validation error message | getType(): ?string | setType(?string type): void |
| `title` | `?string` | Optional | Title of the field validation error | getTitle(): ?string | setTitle(?string title): void |
| `detail` | `?string` | Optional | Detail of the field validation error | getDetail(): ?string | setDetail(?string detail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "fieldName": "fieldName4",
  "valueProvided": "valueProvided2",
  "localisedMessage": "localisedMessage4",
  "type": "type4",
  "title": "title2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

