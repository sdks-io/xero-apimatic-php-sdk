
# Contact Groups

*This model accepts additional fields of type array.*

## Structure

`ContactGroups`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contactGroups` | [`?(ContactGroup[])`](../../doc/models/contact-group.md) | Optional | - | getContactGroups(): ?array | setContactGroups(?array contactGroups): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ContactGroups": [
    {
      "Name": "Name4",
      "Status": "ACTIVE",
      "ContactGroupID": "0000095e-0000-0000-0000-000000000000",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

