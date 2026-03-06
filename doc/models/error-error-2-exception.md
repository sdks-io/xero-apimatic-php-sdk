
# Error Error 2 Exception

Find out more here: [https://developer.xero.com/documentation/projects/projects-response-codes](https://developer.xero.com/documentation/projects/projects-response-codes)

*This model accepts additional fields of type array.*

## Structure

`ErrorError2Exception`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `message` | `?string` | Optional | Exception message | getMessage(): ?string | setMessage(?string message): void |
| `modelState` | `?array` | Optional | Array of Elements of validation Errors | getModelState(): ?array | setModelState(?array modelState): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "message": "message8",
  "modelState": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

