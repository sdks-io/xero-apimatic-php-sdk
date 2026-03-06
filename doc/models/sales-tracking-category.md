
# Sales Tracking Category

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type array.*

## Structure

`SalesTrackingCategory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trackingCategoryName` | `?string` | Optional | The default sales tracking category name for contacts | getTrackingCategoryName(): ?string | setTrackingCategoryName(?string trackingCategoryName): void |
| `trackingOptionName` | `?string` | Optional | The default purchase tracking category name for contacts | getTrackingOptionName(): ?string | setTrackingOptionName(?string trackingOptionName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TrackingCategoryName": "TrackingCategoryName8",
  "TrackingOptionName": "TrackingOptionName6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

