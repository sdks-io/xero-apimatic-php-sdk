
# Phone

Find out more here: [http://developer.xero.com/documentation/api/types](http://developer.xero.com/documentation/api/types)

*This model accepts additional fields of type array.*

## Structure

`Phone`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `phoneType` | [`?string(PhoneType)`](../../doc/models/phone-type.md) | Optional | - | getPhoneType(): ?string | setPhoneType(?string phoneType): void |
| `phoneNumber` | `?string` | Optional | max length = 50<br><br>**Constraints**: *Maximum Length*: `50` | getPhoneNumber(): ?string | setPhoneNumber(?string phoneNumber): void |
| `phoneAreaCode` | `?string` | Optional | max length = 10<br><br>**Constraints**: *Maximum Length*: `10` | getPhoneAreaCode(): ?string | setPhoneAreaCode(?string phoneAreaCode): void |
| `phoneCountryCode` | `?string` | Optional | max length = 20<br><br>**Constraints**: *Maximum Length*: `20` | getPhoneCountryCode(): ?string | setPhoneCountryCode(?string phoneCountryCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "PhoneType": "FAX",
  "PhoneNumber": "PhoneNumber0",
  "PhoneAreaCode": "PhoneAreaCode6",
  "PhoneCountryCode": "PhoneCountryCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

