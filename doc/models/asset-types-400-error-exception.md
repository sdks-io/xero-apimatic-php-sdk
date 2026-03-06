
# Asset Types 400 Error Exception

*This model accepts additional fields of type array.*

## Structure

`AssetTypes400ErrorException`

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
      "fieldName": "FixedAssetAccountId",
      "valueProvided": "",
      "localisedMessage": "Fixed Asset Account Id is invalid",
      "type": "http://common.service.xero.com/errors/validation/field",
      "title": "Validation Error",
      "detail": "Fixed Asset Account Id is invalid"
    },
    {
      "fieldName": "DepreciationExpenseAccountId",
      "valueProvided": "",
      "localisedMessage": "Depreciation Expense Account Id is invalid",
      "type": "http://common.service.xero.com/errors/validation/field",
      "title": "Validation Error",
      "detail": "Depreciation Expense Account Id is invalid"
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

