# Asset

```php
$assetApi = $client->getAssetApi();
```

## Class Name

`AssetApi`

## Methods

* [Get Assets](../../doc/controllers/asset.md#get-assets)
* [Create Asset](../../doc/controllers/asset.md#create-asset)
* [Get Asset by Id](../../doc/controllers/asset.md#get-asset-by-id)
* [Get Asset Types](../../doc/controllers/asset.md#get-asset-types)
* [Create Asset Type](../../doc/controllers/asset.md#create-asset-type)
* [Get Asset Settings](../../doc/controllers/asset.md#get-asset-settings)


# Get Assets

By passing in the appropriate options, you can search for available fixed asset in the system

```php
function getAssets(
    string $xeroTenantId,
    string $status,
    ?int $page = null,
    ?int $pageSize = null,
    ?string $orderBy = null,
    ?string $sortDirection = null,
    ?string $filterBy = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `status` | [`string(AssetStatusQueryParam)`](../../doc/models/asset-status-query-param.md) | Query, Required | Required when retrieving a collection of assets. See Asset Status Codes |
| `page` | `?int` | Query, Optional | Results are paged. This specifies which page of the results to return. The default page is 1. |
| `pageSize` | `?int` | Query, Optional | The number of records returned per page. By default the number of records returned is 10. |
| `orderBy` | [`?string(OrderBy)`](../../doc/models/order-by.md) | Query, Optional | Requests can be ordered by AssetType, AssetName, AssetNumber, PurchaseDate and PurchasePrice. If the asset status is DISPOSED it also allows DisposalDate and DisposalPrice. |
| `sortDirection` | [`?string(SortDirection)`](../../doc/models/sort-direction.md) | Query, Optional | ASC or DESC |
| `filterBy` | `?string` | Query, Optional | A string that can be used to filter the list to only return assets containing the text. Checks it against the AssetName, AssetNumber, Description and AssetTypeName fields. |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$status = AssetStatusQueryParam::DRAFT;

$page = 1;

$pageSize = 5;

$orderBy = OrderBy::ASSETNAME;

$filterBy = 'Company Car';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->getAssets(
    $xeroTenantId,
    $status,
    $page,
    $pageSize,
    $orderBy,
    null,
    $filterBy
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Assets:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiException` |


# Create Asset

Adds an asset to the system

```php
function createAsset(string $xeroTenantId, Asset $body, ?string $idempotencyKey = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`Asset`](../../doc/models/asset.md) | Body, Required | Fixed asset you are creating |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`assets`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Asset`](../../doc/models/asset.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$body = AssetBuilder::init(
    'Computer74863'
)
    ->assetNumber('123477544')
    ->purchaseDate(DateTimeHelper::fromSimpleDate('2020-01-01'))
    ->purchasePrice(100)
    ->disposalPrice(23.23)
    ->assetStatus(AssetStatus::DRAFT)
    ->bookDepreciationSetting(
        BookDepreciationSettingBuilder::init()
            ->depreciationMethod(DepreciationMethod::STRAIGHTLINE)
            ->averagingMethod(AveragingMethod::ACTUALDAYS)
            ->depreciationRate(0.5)
            ->depreciationCalculationMethod(DepreciationCalculationMethod::NONE)
            ->build()
    )
    ->bookDepreciationDetail(
        BookDepreciationDetailBuilder::init()
            ->currentCapitalGain(5.32)
            ->currentGainLoss(3.88)
            ->depreciationStartDate(DateTimeHelper::fromSimpleDate('2020-01-02'))
            ->costLimit(100)
            ->currentAccumDepreciationAmount(2.25)
            ->build()
    )
    ->additionalProperty('AccountingBookValue', ApiHelper::deserialize('99.5'))
    ->build();

$idempotencyKey = 'KEY_VALUE';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->createAsset(
    $xeroTenantId,
    $body,
    $idempotencyKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Asset:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | invalid input, object invalid | [`Assets400ErrorException`](../../doc/models/assets-400-error-exception.md) |


# Get Asset by Id

By passing in the appropriate asset id, you can search for
a specific fixed asset in the system

```php
function getAssetById(string $xeroTenantId, string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `id` | `string` | Template, Required | fixed asset id for single object |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Asset`](../../doc/models/asset.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$id = '00000000-0000-0000-0000-000000000000';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->getAssetById(
    $xeroTenantId,
    $id
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Asset:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiException` |


# Get Asset Types

By passing in the appropriate options, you can search for available fixed asset types in the system

```php
function getAssetTypes(string $xeroTenantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetType[]`](../../doc/models/asset-type.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->getAssetTypes($xeroTenantId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetType[]:';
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
    "assetTypeId": "710255c6-d2ed-4463-b992-06c8685add5e",
    "assetTypeName": "Computer Equipment",
    "fixedAssetAccountId": "37c35de7-8df0-44bf-8e7c-f1f67cf6a278",
    "depreciationExpenseAccountId": "0fbd1820-9dd0-454a-9515-6ec076a84cf7",
    "accumulatedDepreciationAccountId": "512eac06-6894-47cd-b421-673b4ca2693a",
    "bookDepreciationSetting": {
      "depreciableObjectId": "710255c6-d2ed-4463-b992-06c8685add5e",
      "depreciableObjectType": "AssetType",
      "bookEffectiveDateOfChangeId": "39b9c2e9-62b1-4efc-ab75-fa9152ffaa5f",
      "depreciationMethod": "StraightLine",
      "averagingMethod": "FullMonth",
      "depreciationRate": 25.0,
      "depreciationCalculationMethod": "None"
    },
    "taxDepreciationSettings": [],
    "locks": 0,
    "lockPrivateUseAccount": false
  },
  {
    "assetTypeId": "1a398a67-9d9d-4783-8689-14a8efce89d9",
    "assetTypeName": "Machinery97704",
    "fixedAssetAccountId": "5c93f577-c48f-44cd-8593-01489e319c2b",
    "depreciationExpenseAccountId": "adc14376-c960-43f0-b7f3-4063e5098039",
    "accumulatedDepreciationAccountId": "9195cadd-8645-41e6-9f67-7bcd421defe8",
    "bookDepreciationSetting": {
      "depreciableObjectId": "1a398a67-9d9d-4783-8689-14a8efce89d9",
      "depreciableObjectType": "AssetType",
      "bookEffectiveDateOfChangeId": "6d09a96d-7768-4f28-95e8-c9ac870fe36e",
      "depreciationMethod": "DiminishingValue100",
      "averagingMethod": "ActualDays",
      "depreciationRate": 40.0,
      "depreciationCalculationMethod": "None"
    },
    "taxDepreciationSettings": [],
    "locks": 0,
    "lockPrivateUseAccount": false
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiException` |


# Create Asset Type

Adds an fixed asset type to the system

```php
function createAssetType(string $xeroTenantId, AssetType $body, ?string $idempotencyKey = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`AssetType`](../../doc/models/asset-type.md) | Body, Required | Asset type to add |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`assets`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AssetType`](../../doc/models/asset-type.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$body = AssetTypeBuilder::init(
    'Machinery11004',
    BookDepreciationSettingBuilder::init()
        ->depreciationMethod(DepreciationMethod::DIMINISHINGVALUE100)
        ->averagingMethod(AveragingMethod::ACTUALDAYS)
        ->depreciationRate(0.05)
        ->depreciationCalculationMethod(DepreciationCalculationMethod::NONE)
        ->build()
)
    ->fixedAssetAccountId('3d8d063a-c148-4bb8-8b3c-a5e2ad3b1e82')
    ->depreciationExpenseAccountId('d1602f69-f900-4616-8d34-90af393fa368')
    ->accumulatedDepreciationAccountId('9195cadd-8645-41e6-9f67-7bcd421defe8')
    ->build();

$idempotencyKey = 'KEY_VALUE';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->createAssetType(
    $xeroTenantId,
    $body,
    $idempotencyKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AssetType:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "assetTypeId": "85509b5d-308e-420d-9532-b85105058916",
  "assetTypeName": "Machinery11004",
  "fixedAssetAccountId": "3d8d063a-c148-4bb8-8b3c-a5e2ad3b1e82",
  "depreciationExpenseAccountId": "d1602f69-f900-4616-8d34-90af393fa368",
  "accumulatedDepreciationAccountId": "9195cadd-8645-41e6-9f67-7bcd421defe8",
  "bookDepreciationSetting": {
    "depreciableObjectId": "00000000-0000-0000-0000-000000000000",
    "depreciableObjectType": "None",
    "depreciationMethod": "DiminishingValue100",
    "averagingMethod": "ActualDays",
    "depreciationRate": 0.05,
    "depreciationCalculationMethod": "None"
  },
  "locks": 0,
  "lockPrivateUseAccount": false
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | invalid input, object invalid | [`AssetTypes400ErrorException`](../../doc/models/asset-types-400-error-exception.md) |
| 409 | a type already exists | `ApiException` |


# Get Asset Settings

By passing in the appropriate options, you can search for available fixed asset types in the system

```php
function getAssetSettings(string $xeroTenantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Setting`](../../doc/models/setting.md).

## Example Usage

```php
$xeroTenantId = 'YOUR_XERO_TENANT_ID';

$assetApi = $client->getAssetApi();
$apiResponse = $assetApi->getAssetSettings($xeroTenantId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Setting:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiException` |

