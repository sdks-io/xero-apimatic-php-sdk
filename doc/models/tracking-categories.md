
# Tracking Categories

*This model accepts additional fields of type array.*

## Structure

`TrackingCategories`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trackingCategories` | [`?(TrackingCategory[])`](../../doc/models/tracking-category.md) | Optional | - | getTrackingCategories(): ?array | setTrackingCategories(?array trackingCategories): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TrackingCategories": [
    {
      "TrackingCategoryID": "0000262a-0000-0000-0000-000000000000",
      "TrackingOptionID": "0000197a-0000-0000-0000-000000000000",
      "Name": "Name6",
      "Option": "Option4",
      "Status": "ACTIVE",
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

