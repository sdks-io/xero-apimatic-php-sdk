
# Branding Theme

Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)

*This model accepts additional fields of type array.*

## Structure

`BrandingTheme`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `brandingThemeId` | `?string` | Optional | Xero identifier | getBrandingThemeId(): ?string | setBrandingThemeId(?string brandingThemeId): void |
| `name` | `?string` | Optional | Name of branding theme | getName(): ?string | setName(?string name): void |
| `logoUrl` | `?string` | Optional | The location of the image file used as the logo on this branding theme | getLogoUrl(): ?string | setLogoUrl(?string logoUrl): void |
| `type` | [`?string(Type1)`](../../doc/models/type-1.md) | Optional | Always INVOICE | getType(): ?string | setType(?string type): void |
| `sortOrder` | `?int` | Optional | Integer – ranked order of branding theme. The default branding theme has a value of 0 | getSortOrder(): ?int | setSortOrder(?int sortOrder): void |
| `createdDateUtc` | `?string` | Optional | UTC timestamp of creation date of branding theme | getCreatedDateUtc(): ?string | setCreatedDateUtc(?string createdDateUtc): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "BrandingThemeID": "0000052e-0000-0000-0000-000000000000",
  "Name": "Name4",
  "LogoUrl": "LogoUrl0",
  "Type": "INVOICE",
  "SortOrder": 160,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

