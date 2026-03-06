
# Tracking Option

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type array.*

## Structure

`TrackingOption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trackingOptionId` | `?string` | Optional | The Xero identifier for a tracking option e.g. ae777a87-5ef3-4fa0-a4f0-d10e1f13073a | getTrackingOptionId(): ?string | setTrackingOptionId(?string trackingOptionId): void |
| `name` | `?string` | Optional | The name of the tracking option e.g. Marketing, East (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` | getName(): ?string | setName(?string name): void |
| `status` | [`?string(Status10)`](../../doc/models/status-10.md) | Optional | The status of a tracking option | getStatus(): ?string | setStatus(?string status): void |
| `trackingCategoryId` | `?string` | Optional | Filter by a tracking category e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getTrackingCategoryId(): ?string | setTrackingCategoryId(?string trackingCategoryId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TrackingOptionID": "0000171e-0000-0000-0000-000000000000",
  "Name": "Name8",
  "Status": "ACTIVE",
  "TrackingCategoryID": "00000176-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

