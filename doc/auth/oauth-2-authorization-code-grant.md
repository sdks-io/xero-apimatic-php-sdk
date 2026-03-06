
# OAuth 2 Authorization Code Grant



Documentation for accessing and setting credentials for OAuth2.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| OAuthClientId | `string` | OAuth 2 Client ID | `oauthClientId` | `getOauthClientId()` |
| OAuthClientSecret | `string` | OAuth 2 Client Secret | `oauthClientSecret` | `getOauthClientSecret()` |
| OAuthRedirectUri | `string` | OAuth 2 Redirection endpoint or Callback Uri | `oauthRedirectUri` | `getOauthRedirectUri()` |
| OAuthToken | `OauthToken\|null` | Object for storing information about the OAuth token | `oauthToken` | `getOauthToken()` |
| OAuthScopes | `string[]\|null` | List of scopes that apply to the OAuth token | `oauthScopes` | `getOauthScopes()` |
| OAuthClockSkew | `int` | Clock skew time in seconds applied while checking the OAuth Token expiry. | `oauthClockSkew` | - |



**Note:** Auth credentials can be set using `Oauth2CredentialsBuilder::init()` in `oauth2Credentials` method in the client builder and accessed through `getOauth2Credentials` method in the client instance.

## Usage Example

### 1\. Client Initialization

You must initialize the client with *OAuth 2.0 Authorization Code Grant* credentials as shown in the following code snippet.

```php
use XeroApIsLib\Authentication\Oauth2CredentialsBuilder;
use XeroApIsLib\Models\OauthScopeOauth2;
use XeroApIsLib\XeroApIsClientBuilder;

$client = XeroApIsClientBuilder::init()
    ->oauth2Credentials(
        Oauth2CredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret',
            'OAuthRedirectUri'
        )
            ->oauthScopes(
                [
                    OauthScopeOauth2::EMAIL,
                    OauthScopeOauth2::OPENID
                ]
            )
    )
    ->build();
```



Your application must obtain user authorization before it can execute an endpoint call in case this SDK chooses to use *OAuth 2.0 Authorization Code Grant*. This authorization includes the following steps

### 2\. Obtain user consent

To obtain user's consent, you must redirect the user to the authorization page.The `buildAuthorizationUrl()` method creates the URL to the authorization page. You must have initialized the client with scopes for which you need permission to access.

```php
$authUrl = $client->getOauth2Credentials()->buildAuthorizationUrl();
header('Location: ' . filter_var($authUrl, FILTER_SANITIZE_URL));
```

### 3\. Handle the OAuth server response

Once the user responds to the consent request, the OAuth 2.0 server responds to your application's access request by redirecting the user to the redirect URI specified set in `Configuration`.

If the user approves the request, the authorization code will be sent as the `code` query string:

```
https://example.com/oauth/callback?code=XXXXXXXXXXXXXXXXXXXXXXXXX
```

If the user does not approve the request, the response contains an `error` query string:

```
https://example.com/oauth/callback?error=access_denied
```

### 4\. Authorize the client using the code

After the server receives the code, it can exchange this for an *access token*. The access token is an object containing information for authorizing client requests and refreshing the token itself.

```php
try {
    $token = $client->getOauth2Credentials()->fetchToken($_GET['code']);
    // re-build the client with oauth token
    $client = $client
        ->toBuilder()
        ->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))
        ->build();
} catch (XeroApIsLib\Exceptions\ApiException $e) {
    // handle exception
}
```

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScopeOauth2`](../../doc/models/oauth-scope-oauth-2.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `EMAIL` | Grant read-only access to your email |
| `OPENID` | Grant read-only access to your open id |
| `PROFILE` | your profile information |
| `ACCOUNTING_ATTACHMENTS` | Grant read-write access to attachments |
| `ACCOUNTING_ATTACHMENTS_READ` | Grant read-only access to attachments |
| `ACCOUNTING_BUDGETS_READ` | Grant read-only access to read budgets |
| `ACCOUNTING_CONTACTS` | Grant read-write access to contacts and contact groups |
| `ACCOUNTING_CONTACTS_READ` | Grant read-only access to contacts and contact groups |
| `ACCOUNTING_JOURNALS_READ` | Grant read-only access to journals |
| `ACCOUNTING_REPORTS_READ` | Grant read-only access to accounting reports |
| `ACCOUNTING_REPORTS_TENNINETYNINE_READ` | Grant read-only access to 1099 reports |
| `ACCOUNTING_SETTINGS` | Grant read-write access to organisation and account settings |
| `ACCOUNTING_SETTINGS_READ` | Grant read-only access to organisation and account settings |
| `ACCOUNTING_TRANSACTIONS` | Grant read-write access to bank transactions, credit notes, invoices, repeating invoices |
| `ACCOUNTING_TRANSACTIONS_READ` | Grant read-only access to invoices |
| `PAYMENTSERVICES` | Grant read-write access to payment services |
| `ASSETS` | Grant read-write access to fixed assets |
| `ASSETS_READ` | Grant read-only access to fixed assets |
| `BANKFEEDS` | Grant read-write access to bankfeeds |
| `PROJECTS` | Grant read-write access to projects |
| `PROJECTS_READ` | Grant read-only access to projects |

### Refreshing the token

An access token may expire after sometime. To extend its lifetime, you must refresh the token.

```php
if ($client->getOauth2Credentials()->isTokenExpired()) {
    try {
        $token = $client->getOauth2Credentials()->refreshToken();
        // re-build the client with oauth token
        $client = $client
            ->toBuilder()
            ->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))
            ->build();
    } catch (XeroApIsLib\Exceptions\ApiException $e) {
        // handle exception
    }
}
```

If a token expires, an exception will be thrown before the next endpoint call requiring authentication.

### Storing an access token for reuse

It is recommended that you store the access token for reuse.

```php
// store token
$_SESSION['access_token'] = $client->getOauth2Credentials()->getOauthToken();
```

### Creating a client from a stored token

To authorize a client using a stored access token, just set the access token in Configuration along with the other configuration parameters before creating the client:

```php
// load token later...
$token = $_SESSION['access_token'];

// re-build the client with oauth token
$client = $client->toBuilder()->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))->build();
```

### Complete example



```php
<?php
require_once __DIR__.'/vendor/autoload.php';

session_start();

use XeroApIsLib\Logging\LoggingConfigurationBuilder;
use XeroApIsLib\Logging\RequestLoggingConfigurationBuilder;
use XeroApIsLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use XeroApIsLib\Environment;
use XeroApIsLib\Authentication\Oauth2CredentialsBuilder;
use XeroApIsLib\Models\OauthScopeOauth2;
use XeroApIsLib\XeroApIsClientBuilder;

$client = XeroApIsClientBuilder::init()
    ->oauth2Credentials(
        Oauth2CredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret',
            'OAuthRedirectUri'
        )
            ->oauthScopes(
                [
                    OauthScopeOauth2::EMAIL,
                    OauthScopeOauth2::OPENID
                ]
            )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();


// Obtain access token, restore from cache if possible
if (isset($_SESSION['access_token'])) {
    $token = $_SESSION['access_token'];
    // re-build the client with oauth token
    $client = $client
        ->toBuilder()
        ->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))
        ->build();
} else {
    try {
        // build authorization url to redirect the user
        $oAuthRedirectUri = $client->getOauth2Credentials()->buildAuthorizationUrl();
        // redirect the user to $oAuthRedirectUri and get a code after the user consent
        header('Location: ' . filter_var($oAuthRedirectUri, FILTER_SANITIZE_URL));

        // fetch an oauth token to authorize the client using the stored code
        $token = $client->getOauth2Credentials()->fetchToken($_GET['code']);
        // re-build the client with oauth token
        $client = $client
            ->toBuilder()
            ->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))
            ->build();

        // store token
        $_SESSION['access_token'] = $token;
    } catch (XeroApIsLib\Exceptions\ApiException $e) {
        // handle exception
    }
}

// check if token gets expired, then try to refresh the token
if ($client->getOauth2Credentials()->isTokenExpired()) {
    try {
        // refresh the token
        $token = $client->getOauth2Credentials()->refreshToken();
        // re-build the client with oauth token
        $client = $client
            ->toBuilder()
            ->oauth2Credentials($client->getOauth2CredentialsBuilder()->oauthToken($token))
            ->build();

        // update the cached token
        $_SESSION['access_token'] = $token;
    } catch (XeroApIsLib\Exceptions\ApiException $e) {
        // handle exception
    }
}

// the client is now authorized; you can use $client to make endpoint calls
```


