
# Refresh Token

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type array.*

## Structure

`RefreshToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `grantType` | `?string` | Optional | Xero grant type | getGrantType(): ?string | setGrantType(?string grantType): void |
| `refreshToken` | `?string` | Optional | refresh token provided during authentication flow | getRefreshToken(): ?string | setRefreshToken(?string refreshToken): void |
| `clientId` | `?string` | Optional | client id for Xero app | getClientId(): ?string | setClientId(?string clientId): void |
| `clientSecret` | `?string` | Optional | client secret for Xero app 2 | getClientSecret(): ?string | setClientSecret(?string clientSecret): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "grant_type": "grant_type2",
  "refresh_token": "refresh_token6",
  "client_id": "client_id8",
  "client_secret": "client_secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

