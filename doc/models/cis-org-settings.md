
# Cis Org Settings

*This model accepts additional fields of type array.*

## Structure

`CisOrgSettings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cisSettings` | [`?(CisOrgSetting[])`](../../doc/models/cis-org-setting.md) | Optional | - | getCisSettings(): ?array | setCisSettings(?array cisSettings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "CISSettings": [
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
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

