
# Tracking Options

*This model accepts additional fields of type array.*

## Structure

`TrackingOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `options` | [`?(TrackingOption[])`](../../doc/models/tracking-option.md) | Optional | - | getOptions(): ?array | setOptions(?array options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Options": [
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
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

