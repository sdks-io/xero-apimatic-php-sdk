
# Error 1

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type array.*

## Structure

`Error1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resourceValidationErrors` | [`?(ResourceValidationErrorsElement[])`](../../doc/models/resource-validation-errors-element.md) | Optional | Array of elements of resource validation errors | getResourceValidationErrors(): ?array | setResourceValidationErrors(?array resourceValidationErrors): void |
| `fieldValidationErrors` | [`?(FieldValidationErrorsElement[])`](../../doc/models/field-validation-errors-element.md) | Optional | Array of elements of field validation errors | getFieldValidationErrors(): ?array | setFieldValidationErrors(?array fieldValidationErrors): void |
| `type` | `?string` | Optional | The internal type of error, not accessible externally | getType(): ?string | setType(?string type): void |
| `title` | `?string` | Optional | Title of the error | getTitle(): ?string | setTitle(?string title): void |
| `detail` | `?string` | Optional | Detail of the error | getDetail(): ?string | setDetail(?string detail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "resourceValidationErrors": [
    {
      "resourceName": "resourceName2",
      "localisedMessage": "localisedMessage2",
      "type": "type6",
      "title": "title0",
      "detail": "detail0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "fieldValidationErrors": [
    {
      "fieldName": "fieldName8",
      "valueProvided": "valueProvided6",
      "localisedMessage": "localisedMessage8",
      "type": "type0",
      "title": "title6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type": "type8",
  "title": "title4",
  "detail": "detail4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

