
# Branding Themes

*This model accepts additional fields of type array.*

## Structure

`BrandingThemes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `brandingThemes` | [`?(BrandingTheme[])`](../../doc/models/branding-theme.md) | Optional | - | getBrandingThemes(): ?array | setBrandingThemes(?array brandingThemes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "BrandingThemes": [
    {
      "BrandingThemeID": "00001a68-0000-0000-0000-000000000000",
      "Name": "Name0",
      "LogoUrl": "LogoUrl6",
      "Type": "INVOICE",
      "SortOrder": 118,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "BrandingThemeID": "00001a68-0000-0000-0000-000000000000",
      "Name": "Name0",
      "LogoUrl": "LogoUrl6",
      "Type": "INVOICE",
      "SortOrder": 118,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

