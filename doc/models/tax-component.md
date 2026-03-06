
# Tax Component

Find out more here: [http://developer.xero.com/documentation/api/tax-rates/](http://developer.xero.com/documentation/api/tax-rates/)

*This model accepts additional fields of type array.*

## Structure

`TaxComponent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | Name of Tax Component | getName(): ?string | setName(?string name): void |
| `rate` | `?float` | Optional | Tax Rate (up to 4dp) | getRate(): ?float | setRate(?float rate): void |
| `isCompound` | `?bool` | Optional | Boolean to describe if Tax rate is compounded. | getIsCompound(): ?bool | setIsCompound(?bool isCompound): void |
| `isNonRecoverable` | `?bool` | Optional | Boolean to describe if tax rate is non-recoverable. Non-recoverable rates are only applicable to Canadian organisations | getIsNonRecoverable(): ?bool | setIsNonRecoverable(?bool isNonRecoverable): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Name": "Name6",
  "Rate": 199.48,
  "IsCompound": false,
  "IsNonRecoverable": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

