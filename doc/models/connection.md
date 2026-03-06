
# Connection

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type array.*

## Structure

`Connection`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | Xero identifier | getId(): ?string | setId(?string id): void |
| `tenantId` | `?string` | Optional | Xero identifier of organisation | getTenantId(): ?string | setTenantId(?string tenantId): void |
| `authEventId` | `?string` | Optional | Identifier shared across connections authorised at the same time | getAuthEventId(): ?string | setAuthEventId(?string authEventId): void |
| `tenantType` | `?string` | Optional | Xero tenant type (i.e. ORGANISATION, PRACTICE) | getTenantType(): ?string | setTenantType(?string tenantType): void |
| `tenantName` | `?string` | Optional | Xero tenant name | getTenantName(): ?string | setTenantName(?string tenantName): void |
| `createdDateUtc` | `?DateTime` | Optional | The date when the user connected this tenant to your app | getCreatedDateUtc(): ?\DateTime | setCreatedDateUtc(?\DateTime createdDateUtc): void |
| `updatedDateUtc` | `?DateTime` | Optional | The date when the user most recently connected this tenant to your app. May differ to the created date if the user has disconnected and subsequently reconnected this tenant to your app. | getUpdatedDateUtc(): ?\DateTime | setUpdatedDateUtc(?\DateTime updatedDateUtc): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "000008bc-0000-0000-0000-000000000000",
  "tenantId": "000018ee-0000-0000-0000-000000000000",
  "authEventId": "00000d1a-0000-0000-0000-000000000000",
  "tenantType": "tenantType6",
  "tenantName": "tenantName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

