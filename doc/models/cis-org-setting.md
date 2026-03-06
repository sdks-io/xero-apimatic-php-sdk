
# Cis Org Setting

Find out more here: [https://developer.xero.com/documentation/api/organisation](https://developer.xero.com/documentation/api/organisation)

*This model accepts additional fields of type array.*

## Structure

`CisOrgSetting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cisContractorEnabled` | `?bool` | Optional | true or false - Boolean that describes if the organisation is a CIS Contractor | getCisContractorEnabled(): ?bool | setCisContractorEnabled(?bool cisContractorEnabled): void |
| `cisSubContractorEnabled` | `?bool` | Optional | true or false - Boolean that describes if the organisation is a CIS SubContractor | getCisSubContractorEnabled(): ?bool | setCisSubContractorEnabled(?bool cisSubContractorEnabled): void |
| `rate` | `?float` | Optional | CIS Deduction rate for the organisation | getRate(): ?float | setRate(?float rate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "CISContractorEnabled": false,
  "CISSubContractorEnabled": false,
  "Rate": 232.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

