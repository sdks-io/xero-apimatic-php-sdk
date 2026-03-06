
# Invoice Address

*This model accepts additional fields of type array.*

## Structure

`InvoiceAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `invoiceAddressType` | [`?string(InvoiceAddressType)`](../../doc/models/invoice-address-type.md) | Optional | Indicates whether the address is defined as origin (FROM) or destination (TO) | getInvoiceAddressType(): ?string | setInvoiceAddressType(?string invoiceAddressType): void |
| `addressLine1` | `?string` | Optional | First line of a physical address | getAddressLine1(): ?string | setAddressLine1(?string addressLine1): void |
| `addressLine2` | `?string` | Optional | Second line of a physical address | getAddressLine2(): ?string | setAddressLine2(?string addressLine2): void |
| `addressLine3` | `?string` | Optional | Third line of a physical address | getAddressLine3(): ?string | setAddressLine3(?string addressLine3): void |
| `addressLine4` | `?string` | Optional | Fourth line of a physical address | getAddressLine4(): ?string | setAddressLine4(?string addressLine4): void |
| `city` | `?string` | Optional | City of a physical address | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Optional | Region or state of a physical address | getRegion(): ?string | setRegion(?string region): void |
| `postalCode` | `?string` | Optional | Postal code of a physical address | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | Country of a physical address | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "InvoiceAddressType": "FROM",
  "AddressLine1": "AddressLine16",
  "AddressLine2": "AddressLine20",
  "AddressLine3": "AddressLine38",
  "AddressLine4": "AddressLine46",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

