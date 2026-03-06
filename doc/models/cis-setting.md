
# Cis Setting

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type array.*

## Structure

`CisSetting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cisEnabled` | `?bool` | Optional | Boolean that describes if the contact is a CIS Subcontractor | getCisEnabled(): ?bool | setCisEnabled(?bool cisEnabled): void |
| `rate` | `?float` | Optional | CIS Deduction rate for the contact if he is a subcontractor. If the contact is not CISEnabled, then the rate is not returned | getRate(): ?float | setRate(?float rate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "CISEnabled": false,
  "Rate": 122.48,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

