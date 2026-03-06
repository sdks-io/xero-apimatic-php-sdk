
# User

Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/)

*This model accepts additional fields of type array.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `userId` | `?string` | Optional | Xero identifier | getUserId(): ?string | setUserId(?string userId): void |
| `emailAddress` | `?string` | Optional | Email address of user | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `firstName` | `?string` | Optional | First name of user | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name of user | getLastName(): ?string | setLastName(?string lastName): void |
| `updatedDateUtc` | `?string` | Optional | Timestamp of last change to user | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `isSubscriber` | `?bool` | Optional | Boolean to indicate if user is the subscriber | getIsSubscriber(): ?bool | setIsSubscriber(?bool isSubscriber): void |
| `organisationRole` | [`?string(OrganisationRole)`](../../doc/models/organisation-role.md) | Optional | User role that defines permissions in Xero and via API (READONLY, INVOICEONLY, STANDARD, FINANCIALADVISER, etc) | getOrganisationRole(): ?string | setOrganisationRole(?string organisationRole): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "UserID": "00000970-0000-0000-0000-000000000000",
  "EmailAddress": "EmailAddress2",
  "FirstName": "FirstName8",
  "LastName": "LastName2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

