
# Contact Group

Find out more here: [http://developer.xero.com/documentation/api/contactgroups/](http://developer.xero.com/documentation/api/contactgroups/)

*This model accepts additional fields of type array.*

## Structure

`ContactGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | The Name of the contact group. Required when creating a new contact  group | getName(): ?string | setName(?string name): void |
| `status` | [`?string(Status1)`](../../doc/models/status-1.md) | Optional | The Status of a contact group. To delete a contact group update the status to DELETED. Only contact groups with a status of ACTIVE are returned on GETs. | getStatus(): ?string | setStatus(?string status): void |
| `contactGroupId` | `?string` | Optional | The Xero identifier for an contact group – specified as a string following the endpoint name. e.g. /297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getContactGroupId(): ?string | setContactGroupId(?string contactGroupId): void |
| `contacts` | [`?(Contact[])`](../../doc/models/contact.md) | Optional | The ContactID and Name of Contacts in a contact group. Returned on GETs when the ContactGroupID is supplied in the URL. | getContacts(): ?array | setContacts(?array contacts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Name": "Name8",
  "Status": "ACTIVE",
  "ContactGroupID": "000005c0-0000-0000-0000-000000000000",
  "Contacts": [
    {
      "ContactID": "00001980-0000-0000-0000-000000000000",
      "MergedToContactID": "00001eac-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber0",
      "AccountNumber": "AccountNumber6",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ContactID": "00001980-0000-0000-0000-000000000000",
      "MergedToContactID": "00001eac-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber0",
      "AccountNumber": "AccountNumber6",
      "ContactStatus": "ARCHIVED",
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

