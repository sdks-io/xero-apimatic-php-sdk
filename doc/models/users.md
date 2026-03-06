
# Users

*This model accepts additional fields of type array.*

## Structure

`Users`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `users` | [`?(User[])`](../../doc/models/user.md) | Optional | - | getUsers(): ?array | setUsers(?array users): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Users": [
    {
      "UserID": "000011ac-0000-0000-0000-000000000000",
      "EmailAddress": "EmailAddress0",
      "FirstName": "FirstName0",
      "LastName": "LastName0",
      "UpdatedDateUTC": "UpdatedDateUTC0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

