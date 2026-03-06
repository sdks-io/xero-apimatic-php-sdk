
# Employees

*This model accepts additional fields of type array.*

## Structure

`Employees`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `employees` | [`?(Employee[])`](../../doc/models/employee.md) | Optional | - | getEmployees(): ?array | setEmployees(?array employees): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Employees": [
    {
      "EmployeeID": "000009cc-0000-0000-0000-000000000000",
      "Status": "GDPRREQUEST",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

