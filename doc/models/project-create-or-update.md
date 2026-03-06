
# Project Create or Update

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type array.*

## Structure

`ProjectCreateOrUpdate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contactId` | `?string` | Optional | Identifier of the contact this project was created for.<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts)<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts) | getContactId(): ?string | setContactId(?string contactId): void |
| `name` | `string` | Required | Name of the project. | getName(): string | setName(string name): void |
| `estimateAmount` | `?float` | Optional | - | getEstimateAmount(): ?float | setEstimateAmount(?float estimateAmount): void |
| `deadlineUtc` | `?DateTime` | Optional | Deadline for the project. UTC Date Time in ISO-8601 format. | getDeadlineUtc(): ?\DateTime | setDeadlineUtc(?\DateTime deadlineUtc): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "contactId": "01234567-89ab-cdef-0123-456789abcdef",
  "name": "New Kitchen",
  "estimateAmount": 1.0,
  "deadlineUtc": "12/10/2019 12:59:59",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

