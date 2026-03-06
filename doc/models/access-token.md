
# Access Token

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type array.*

## Structure

`AccessToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `idToken` | `?string` | Optional | Xero unique identifier | getIdToken(): ?string | setIdToken(?string idToken): void |
| `accessToken` | `?string` | Optional | access token provided during authentication flow | getAccessToken(): ?string | setAccessToken(?string accessToken): void |
| `expiresIn` | `?int` | Optional | time in seconds until access token expires. | getExpiresIn(): ?int | setExpiresIn(?int expiresIn): void |
| `tokenType` | `?string` | Optional | type of token i.e. Bearer | getTokenType(): ?string | setTokenType(?string tokenType): void |
| `refreshToken` | `?string` | Optional | token used to refresh an expired access token | getRefreshToken(): ?string | setRefreshToken(?string refreshToken): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id_token": "id_token2",
  "access_token": "access_token8",
  "expires_in": 164,
  "token_type": "token_type8",
  "refresh_token": "refresh_token0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

