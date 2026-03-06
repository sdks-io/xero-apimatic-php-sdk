
# Resource Validation Errors Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type array.*

## Structure

`ResourceValidationErrorsElement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resourceName` | `?string` | Optional | The field name of the erroneous field | getResourceName(): ?string | setResourceName(?string resourceName): void |
| `localisedMessage` | `?string` | Optional | Explanation of the resource validation error | getLocalisedMessage(): ?string | setLocalisedMessage(?string localisedMessage): void |
| `type` | `?string` | Optional | Internal type of the resource error message | getType(): ?string | setType(?string type): void |
| `title` | `?string` | Optional | Title of the resource validation error | getTitle(): ?string | setTitle(?string title): void |
| `detail` | `?string` | Optional | Detail of the resource validation error | getDetail(): ?string | setDetail(?string detail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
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
```

