
# Contact Person

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type array.*

## Structure

`ContactPerson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstName` | `?string` | Optional | First name of person | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name of person | getLastName(): ?string | setLastName(?string lastName): void |
| `emailAddress` | `?string` | Optional | Email address of person | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `includeInEmails` | `?bool` | Optional | boolean to indicate whether contact should be included on emails with invoices etc. | getIncludeInEmails(): ?bool | setIncludeInEmails(?bool includeInEmails): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "FirstName": "FirstName2",
  "LastName": "LastName2",
  "EmailAddress": "EmailAddress8",
  "IncludeInEmails": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

