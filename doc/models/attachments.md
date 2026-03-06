
# Attachments

*This model accepts additional fields of type array.*

## Structure

`Attachments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | - | getAttachments(): ?array | setAttachments(?array attachments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "Attachments": [
    {
      "AttachmentID": "00000714-0000-0000-0000-000000000000",
      "FileName": "FileName6",
      "Url": "Url2",
      "MimeType": "MimeType6",
      "ContentLength": 34,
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

