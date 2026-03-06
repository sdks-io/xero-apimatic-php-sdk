
# Error Error 1 Exception

On error, the API consumer will receive an HTTP response with a HTTP Status Code of 4xx or 5xx and a Content-Type of application/problem+json.

*This model accepts additional fields of type array.*

## Structure

`ErrorError1Exception`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `title` | `?string` | Optional | Human readable high level error description. | getTitle(): ?string | setTitle(?string title): void |
| `status` | `?int` | Optional | The numeric HTTP Status Code, e.g. 404 | getStatus(): ?int | setStatus(?int status): void |
| `detail` | `?string` | Optional | Human readable detailed error description. | getDetail(): ?string | setDetail(?string detail): void |
| `type` | [`?string(Type11)`](../../doc/models/type-11.md) | Optional | Identifies the type of error. | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "title": "Invalid Application",
  "status": 403,
  "detail": "The application has not been configured to use these API endpoints.",
  "type": "invalid-application",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

