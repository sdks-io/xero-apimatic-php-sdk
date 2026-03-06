
# Organisations

*This model accepts additional fields of type array.*

## Structure

`Organisations`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `organisations` | [`?(Organisation[])`](../../doc/models/organisation.md) | Optional | - | getOrganisations(): ?array | setOrganisations(?array organisations): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Organisations": [
    {
      "OrganisationID": "00001c90-0000-0000-0000-000000000000",
      "APIKey": "APIKey4",
      "Name": "Name2",
      "LegalName": "LegalName0",
      "PaysTax": false,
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

