
# Attachment

Find out more here: [http://developer.xero.com/documentation/api/attachments/](http://developer.xero.com/documentation/api/attachments/)

*This model accepts additional fields of type array.*

## Structure

`Attachment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `attachmentId` | `?string` | Optional | Unique ID for the file | getAttachmentId(): ?string | setAttachmentId(?string attachmentId): void |
| `fileName` | `?string` | Optional | Name of the file | getFileName(): ?string | setFileName(?string fileName): void |
| `url` | `?string` | Optional | URL to the file on xero.com | getUrl(): ?string | setUrl(?string url): void |
| `mimeType` | `?string` | Optional | Type of file | getMimeType(): ?string | setMimeType(?string mimeType): void |
| `contentLength` | `?int` | Optional | Length of the file content | getContentLength(): ?int | setContentLength(?int contentLength): void |
| `includeOnline` | `?bool` | Optional | Include the file with the online invoice | getIncludeOnline(): ?bool | setIncludeOnline(?bool includeOnline): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "AttachmentID": "00000000-0000-0000-0000-000000000000",
  "FileName": "xero-dev.jpg",
  "Url": "https://api.xero.com/api.xro/2.0/Accounts/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg",
  "MimeType": "image/jpg",
  "ContentLength": 84,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

