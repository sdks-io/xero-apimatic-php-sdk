
# Conversion Date

The date when the organisation starts using Xero

*This model accepts additional fields of type array.*

## Structure

`ConversionDate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `month` | `?int` | Optional | The month the organisation starts using Xero. Value is an integer between 1 and 12 | getMonth(): ?int | setMonth(?int month): void |
| `year` | `?int` | Optional | The year the organisation starts using Xero. Value is an integer greater than 2006 | getYear(): ?int | setYear(?int year): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Month": 1,
  "Year": 2020,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

