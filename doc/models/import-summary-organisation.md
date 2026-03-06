
# Import Summary Organisation

*This model accepts additional fields of type array.*

## Structure

`ImportSummaryOrganisation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `present` | `?bool` | Optional | - | getPresent(): ?bool | setPresent(?bool present): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Present": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

