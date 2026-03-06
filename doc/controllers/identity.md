# Identity

```php
$identityApi = $client->getIdentityApi();
```

## Class Name

`IdentityApi`

## Methods

* [Get Connections](../../doc/controllers/identity.md#get-connections)
* [Delete Connection](../../doc/controllers/identity.md#delete-connection)


# Get Connections

Override the base server url that include version

```php
function getConnections(?string $authEventId = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authEventId` | `?string` | Query, Optional | Filter by authEventId |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Connection[]`](../../doc/models/connection.md).

## Example Usage

```php
$authEventId = '00000000-0000-0000-0000-000000000000';

$identityApi = $client->getIdentityApi();
$apiResponse = $identityApi->getConnections($authEventId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Connection[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
[
  {
    "id": "7cb59f93-2964-421d-bb5e-a0f7a4572a44",
    "tenantId": "fe79f7dd-b6d4-4a92-ba7b-538af6289c58",
    "tenantName": "Demo Company (NZ)",
    "tenantType": "ORGANISATION",
    "createdDateUtc": "2019-12-07T18:46:19.5165400",
    "updatedDateUtc": "2019-12-07T18:46:19.5187840"
  }
]
```


# Delete Connection

Override the base server url that include version

```php
function deleteConnection(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | Unique identifier for retrieving single object |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '00001770-0000-0000-0000-000000000000';

$identityApi = $client->getIdentityApi();
$apiResponse = $identityApi->deleteConnection($id);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Resource not found | `ApiException` |

