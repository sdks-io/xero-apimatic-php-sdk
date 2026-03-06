
# Employee

Find out more here: [http://developer.xero.com/documentation/api/employees/](http://developer.xero.com/documentation/api/employees/)

*This model accepts additional fields of type array.*

## Structure

`Employee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `employeeId` | `?string` | Optional | The Xero identifier for an employee e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getEmployeeId(): ?string | setEmployeeId(?string employeeId): void |
| `status` | [`?string(Status11)`](../../doc/models/status-11.md) | Optional | Current status of an employee – see contact status types | getStatus(): ?string | setStatus(?string status): void |
| `firstName` | `?string` | Optional | First name of an employee (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name of an employee (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getLastName(): ?string | setLastName(?string lastName): void |
| `externalLink` | [`?ExternalLink`](../../doc/models/external-link.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) | getExternalLink(): ?ExternalLink | setExternalLink(?ExternalLink externalLink): void |
| `updatedDateUtc` | `?string` | Optional | - | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `statusAttributeString` | `?string` | Optional | A string to indicate if a invoice status | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "StatusAttributeString": "ERROR",
  "EmployeeID": "00001372-0000-0000-0000-000000000000",
  "Status": "ACTIVE",
  "FirstName": "FirstName8",
  "LastName": "LastName8",
  "ExternalLink": {
    "LinkType": "Twitter",
    "Url": "Url4",
    "Description": "Description8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

