
# Line Item Tracking

Find out more here: [https://developer.xero.com/documentation/api/invoices#post](https://developer.xero.com/documentation/api/invoices#post)

*This model accepts additional fields of type array.*

## Structure

`LineItemTracking`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trackingCategoryId` | `?string` | Optional | The Xero identifier for a tracking category | getTrackingCategoryId(): ?string | setTrackingCategoryId(?string trackingCategoryId): void |
| `trackingOptionId` | `?string` | Optional | The Xero identifier for a tracking category option | getTrackingOptionId(): ?string | setTrackingOptionId(?string trackingOptionId): void |
| `name` | `?string` | Optional | The name of the tracking category<br><br>**Constraints**: *Maximum Length*: `100` | getName(): ?string | setName(?string name): void |
| `option` | `?string` | Optional | See Tracking Options | getOption(): ?string | setOption(?string option): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TrackingCategoryID": "00000000-0000-0000-0000-000000000000",
  "TrackingOptionID": "00000000-0000-0000-0000-000000000000",
  "Name": "Region",
  "Option": "North",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

