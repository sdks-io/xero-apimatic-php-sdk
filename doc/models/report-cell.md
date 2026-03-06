
# Report Cell

*This model accepts additional fields of type array.*

## Structure

`ReportCell`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `value` | `?string` | Optional | - | getValue(): ?string | setValue(?string value): void |
| `attributes` | [`?(ReportAttribute[])`](../../doc/models/report-attribute.md) | Optional | - | getAttributes(): ?array | setAttributes(?array attributes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Value": "Value6",
  "Attributes": [
    {
      "Id": "Id4",
      "Value": "Value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Id": "Id4",
      "Value": "Value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Id": "Id4",
      "Value": "Value6",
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

