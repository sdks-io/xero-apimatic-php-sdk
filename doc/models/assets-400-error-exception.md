
# Assets 400 Error Exception

*This model accepts additional fields of type array.*

## Structure

`Assets400ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resourceValidationErrors` | `string[]` | Required | - | getResourceValidationErrors(): array | setResourceValidationErrors(array resourceValidationErrors): void |
| `fieldValidationErrors` | `array[]` | Required | - | getFieldValidationErrors(): array | setFieldValidationErrors(array fieldValidationErrors): void |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `title` | `string` | Required | - | getTitle(): string | setTitle(string title): void |
| `detail` | `string` | Required | - | getDetail(): string | setDetail(string detail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "resourceValidationErrors": [],
  "fieldValidationErrors": [
    {
      "fieldName": "BookDepreciationSetting.DepreciationRate",
      "valueProvided": "",
      "localisedMessage": "Can''t have both Depreciation Rate and Effective Life",
      "type": "http://common.service.xero.com/errors/validation/field",
      "title": "Validation Error",
      "detail": "Can''t have both Depreciation Rate and Effective Life"
    }
  ],
  "type": "http://common.service.xero.com/errors/validation",
  "title": "The resource update failed validation.",
  "detail": "Validation Errors",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

