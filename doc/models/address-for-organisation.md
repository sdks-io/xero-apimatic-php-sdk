
# Address for Organisation

Find out more here: [http://developer.xero.com/documentation/api/types](http://developer.xero.com/documentation/api/types)

*This model accepts additional fields of type array.*

## Structure

`AddressForOrganisation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `addressType` | [`?string(AddressType)`](../../doc/models/address-type.md) | Optional | define the type of address | getAddressType(): ?string | setAddressType(?string addressType): void |
| `addressLine1` | `?string` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` | getAddressLine1(): ?string | setAddressLine1(?string addressLine1): void |
| `addressLine2` | `?string` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` | getAddressLine2(): ?string | setAddressLine2(?string addressLine2): void |
| `addressLine3` | `?string` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` | getAddressLine3(): ?string | setAddressLine3(?string addressLine3): void |
| `addressLine4` | `?string` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` | getAddressLine4(): ?string | setAddressLine4(?string addressLine4): void |
| `city` | `?string` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` | getRegion(): ?string | setRegion(?string region): void |
| `postalCode` | `?string` | Optional | max length = 50<br><br>**Constraints**: *Maximum Length*: `50` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | max length = 50, [A-Z], [a-z] only<br><br>**Constraints**: *Maximum Length*: `50` | getCountry(): ?string | setCountry(?string country): void |
| `attentionTo` | `?string` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` | getAttentionTo(): ?string | setAttentionTo(?string attentionTo): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "AddressType": "POBOX",
  "AddressLine1": "AddressLine18",
  "AddressLine2": "AddressLine22",
  "AddressLine3": "AddressLine36",
  "AddressLine4": "AddressLine48",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

