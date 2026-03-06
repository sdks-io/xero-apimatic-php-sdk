
# Getting Started with XERO APIs

## Introduction

The Assets API exposes fixed asset related functions of the Xero Accounting application and can be used for a variety of purposes such as creating assets, retrieving asset valuations etc., The Bank Feeds API is a closed API that is only available to financial institutions that have an established financial services partnership with Xero. If you're an existing financial services partner that wants access, contact your local Partner Manager. If you're a financial institution who wants to provide bank feeds to your business customers, contact us to become a financial services partner., These endpoints are related to managing authentication tokens and identity for Xero API, This is the Xero Projects API

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "xero-apimatic/xero-apimatic-sdk:1.0.0"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "xero-apimatic/xero-apimatic-sdk": "1.0.0"
}
```

You can also view the package at:
https://packagist.org/packages/xero-apimatic/xero-apimatic-sdk#1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| oauth2Credentials | [`Oauth2Credentials`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```php
use XeroApIsLib\Logging\LoggingConfigurationBuilder;
use XeroApIsLib\Logging\RequestLoggingConfigurationBuilder;
use XeroApIsLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use XeroApIsLib\Environment;
use XeroApIsLib\Authentication\Oauth2CredentialsBuilder;
use XeroApIsLib\Models\OauthScopeOauth2;
use XeroApIsLib\Authentication\BasicAuthCredentialsBuilder;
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
    ->basicAuthCredentials(
        BasicAuthCredentialsBuilder::init(
            'Username',
            'Password'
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
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** The Xero Accounting API exposes accounting and related functions of the main Xero application and can be used for a variety of purposes such as creating transactions like invoices and credit notes, right through to extracting accounting data via our reports endpoint., Xero API servers, Xero Bank Feeds API base url, Xero Identity service API, Xero API server for projects |

## Authorization

This API uses the following authentication schemes.

* [`OAuth2 (OAuth 2 Authorization Code Grant)`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/auth/oauth-2-authorization-code-grant.md)
* [`BasicAuth (Basic Authentication)`](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/auth/basic-authentication.md)

## List of APIs

* [Accounting](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/controllers/accounting.md)
* [Asset](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/controllers/asset.md)
* [Bank Feeds](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/controllers/bank-feeds.md)
* [Identity](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/controllers/identity.md)
* [Project](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/controllers/project.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [FileWrapper](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/file-wrapper.md)
* [ApiResponse](https://www.github.com/sdks-io/xero-apimatic-php-sdk/tree/1.0.0/doc/api-response.md)

