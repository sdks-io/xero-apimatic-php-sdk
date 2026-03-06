
# External Link

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type array.*

## Structure

`ExternalLink`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `linkType` | [`?string(LinkType)`](../../doc/models/link-type.md) | Optional | See External link types | getLinkType(): ?string | setLinkType(?string linkType): void |
| `url` | `?string` | Optional | URL for service e.g. http://twitter.com/xeroapi | getUrl(): ?string | setUrl(?string url): void |
| `description` | `?string` | Optional | - | getDescription(): ?string | setDescription(?string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "LinkType": "Twitter",
  "Url": "Url4",
  "Description": "Description8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

