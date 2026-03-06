
# Tracking Category

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type array.*

## Structure

`TrackingCategory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `trackingCategoryId` | `?string` | Optional | The Xero identifier for a tracking category e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 | getTrackingCategoryId(): ?string | setTrackingCategoryId(?string trackingCategoryId): void |
| `trackingOptionId` | `?string` | Optional | The Xero identifier for a tracking option e.g. dc54c220-0140-495a-b925-3246adc0075f | getTrackingOptionId(): ?string | setTrackingOptionId(?string trackingOptionId): void |
| `name` | `?string` | Optional | The name of the tracking category e.g. Department, Region (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` | getName(): ?string | setName(?string name): void |
| `option` | `?string` | Optional | The option name of the tracking option e.g. East, West (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` | getOption(): ?string | setOption(?string option): void |
| `status` | [`?string(Status9)`](../../doc/models/status-9.md) | Optional | The status of a tracking category | getStatus(): ?string | setStatus(?string status): void |
| `options` | [`?(TrackingOption[])`](../../doc/models/tracking-option.md) | Optional | See Tracking Options | getOptions(): ?array | setOptions(?array options): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "TrackingCategoryID": "0000106e-0000-0000-0000-000000000000",
  "TrackingOptionID": "00000826-0000-0000-0000-000000000000",
  "Name": "Name0",
  "Option": "Option0",
  "Status": "ARCHIVED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

