
# Project User

Find out more here: [https://developer.xero.com/documentation/projects/users](https://developer.xero.com/documentation/projects/users)

*This model accepts additional fields of type array.*

## Structure

`ProjectUser`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `userId` | `?string` | Optional | Identifier of the user of the project. | getUserId(): ?string | setUserId(?string userId): void |
| `name` | `?string` | Optional | Full name of the user. | getName(): ?string | setName(?string name): void |
| `email` | `?string` | Optional | Email address of the user. | getEmail(): ?string | setEmail(?string email): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "userId": "254553fa-2be8-4991-bd5e-70a97ea12ef8",
  "name": "Sidney Allen",
  "email": "sidneyallen@xero.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

