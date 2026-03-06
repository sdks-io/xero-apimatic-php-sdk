# Project

```php
$projectApi = $client->getProjectApi();
```

## Class Name

`ProjectApi`

## Methods

* [Get Projects](../../doc/controllers/project.md#get-projects)
* [Create Project](../../doc/controllers/project.md#create-project)
* [Get Project](../../doc/controllers/project.md#get-project)
* [Update Project](../../doc/controllers/project.md#update-project)
* [Patch Project](../../doc/controllers/project.md#patch-project)
* [Get Project Users](../../doc/controllers/project.md#get-project-users)
* [Get Tasks](../../doc/controllers/project.md#get-tasks)
* [Create Task](../../doc/controllers/project.md#create-task)
* [Get Task](../../doc/controllers/project.md#get-task)
* [Update Task](../../doc/controllers/project.md#update-task)
* [Delete Task](../../doc/controllers/project.md#delete-task)
* [Get Time Entries](../../doc/controllers/project.md#get-time-entries)
* [Create Time Entry](../../doc/controllers/project.md#create-time-entry)
* [Get Time Entry](../../doc/controllers/project.md#get-time-entry)
* [Update Time Entry](../../doc/controllers/project.md#update-time-entry)
* [Delete Time Entry](../../doc/controllers/project.md#delete-time-entry)


# Get Projects

Allows you to retrieve, create and update projects.

```php
function getProjects(
    string $xeroTenantId,
    ?array $projectIds = null,
    ?string $contactId = null,
    ?string $states = null,
    ?int $page = 1,
    ?int $pageSize = 50
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectIds` | `?(string[])` | Query, Optional | Search for all projects that match a comma separated list of projectIds |
| `contactId` | `?string` | Query, Optional | Filter for projects for a specific contact |
| `states` | `?string` | Query, Optional | Filter for projects in a particular state (INPROGRESS or CLOSED) |
| `page` | `?int` | Query, Optional | set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0.<br><br>**Default**: `1` |
| `pageSize` | `?int` | Query, Optional | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500.<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 500` |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Projects`](../../doc/models/projects.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$page = 1;

$pageSize = 100;

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getProjects(
    $xeroTenantId,
    null,
    null,
    null,
    $page,
    $pageSize
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Projects:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "pageCount": 1,
    "itemCount": 9
  },
  "items": [
    {
      "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
      "contactId": "216830cb-9a68-487e-928b-c1a7ccc4fc81",
      "name": "FooProject28916",
      "currencyCode": "AUD",
      "minutesLogged": 180,
      "totalTaskAmount": {
        "currency": "AUD",
        "value": 60.0
      },
      "totalExpenseAmount": {
        "currency": "AUD",
        "value": 499.0
      },
      "minutesToBeInvoiced": 180,
      "taskAmountToBeInvoiced": {
        "currency": "AUD",
        "value": 60.0
      },
      "taskAmountInvoiced": {
        "currency": "AUD",
        "value": 0.0
      },
      "expenseAmountToBeInvoiced": {
        "currency": "AUD",
        "value": 499.0
      },
      "expenseAmountInvoiced": {
        "currency": "AUD",
        "value": 0.0
      },
      "projectAmountInvoiced": {
        "currency": "AUD",
        "value": 0.0
      },
      "deposit": {
        "currency": "AUD",
        "value": 0.0
      },
      "depositApplied": {
        "currency": "AUD",
        "value": 0.0
      },
      "creditNoteAmount": {
        "currency": "AUD",
        "value": 0.0
      },
      "totalInvoiced": {
        "currency": "AUD",
        "value": 0.0
      },
      "totalToBeInvoiced": {
        "currency": "AUD",
        "value": 559.0
      },
      "deadlineUtc": "2020-03-03T15:00:00Z",
      "estimate": {
        "currency": "AUD",
        "value": 99.99
      },
      "status": "INPROGRESS"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Create Project

```php
function createProject(
    string $xeroTenantId,
    ProjectCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`ProjectCreateOrUpdate`](../../doc/models/project-create-or-update.md) | Body, Required | Create a new project with ProjectCreateOrUpdate object |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Project`](../../doc/models/project.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$body = ProjectCreateOrUpdateBuilder::init(
    'New Kitchen'
)
    ->contactId('00000000-0000-0000-000-000000000000')
    ->estimateAmount(99.99)
    ->deadlineUtc(DateTimeHelper::fromRfc3339DateTime('2019-12-10T12:59:59Z'))
    ->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->createProject(
    $xeroTenantId,
    $body,
    $idempotencyKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Project:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "projectId": "ed957eee-bc6f-4f52-a663-aa42e6af9620",
  "contactId": "216830cb-9a68-487e-928b-c1a7ccc4fc81",
  "name": "New Kitchen",
  "currencyCode": "AUD",
  "minutesLogged": 0,
  "totalTaskAmount": {
    "currency": "AUD",
    "value": 0.0
  },
  "totalExpenseAmount": {
    "currency": "AUD",
    "value": 0.0
  },
  "minutesToBeInvoiced": 0,
  "taskAmountToBeInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "taskAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "expenseAmountToBeInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "expenseAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "projectAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "deposit": {
    "currency": "AUD",
    "value": 0.0
  },
  "depositApplied": {
    "currency": "AUD",
    "value": 0.0
  },
  "creditNoteAmount": {
    "currency": "AUD",
    "value": 0.0
  },
  "totalInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "totalToBeInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "deadlineUtc": "2020-03-03T15:00:00Z",
  "estimate": {
    "currency": "AUD",
    "value": 99.99
  },
  "status": "INPROGRESS"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Project

Allows you to retrieve a specific project using the projectId

```php
function getProject(string $xeroTenantId, string $projectId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Project`](../../doc/models/project.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getProject(
    $xeroTenantId,
    $projectId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Project:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
  "contactId": "216830cb-9a68-487e-928b-c1a7ccc4fc81",
  "name": "Remodeling 2012",
  "currencyCode": "AUD",
  "minutesLogged": 180,
  "totalTaskAmount": {
    "currency": "AUD",
    "value": 60.0
  },
  "totalExpenseAmount": {
    "currency": "AUD",
    "value": 499.0
  },
  "minutesToBeInvoiced": 180,
  "taskAmountToBeInvoiced": {
    "currency": "AUD",
    "value": 60.0
  },
  "taskAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "expenseAmountToBeInvoiced": {
    "currency": "AUD",
    "value": 499.0
  },
  "expenseAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "projectAmountInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "deposit": {
    "currency": "AUD",
    "value": 0.0
  },
  "depositApplied": {
    "currency": "AUD",
    "value": 0.0
  },
  "creditNoteAmount": {
    "currency": "AUD",
    "value": 0.0
  },
  "totalInvoiced": {
    "currency": "AUD",
    "value": 0.0
  },
  "totalToBeInvoiced": {
    "currency": "AUD",
    "value": 559.0
  },
  "deadlineUtc": "2020-03-03T15:00:00Z",
  "estimate": {
    "currency": "AUD",
    "value": 99.99
  },
  "status": "INPROGRESS"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Update Project

Allows you to update a specific projects.

```php
function updateProject(
    string $xeroTenantId,
    string $projectId,
    ProjectCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `body` | [`ProjectCreateOrUpdate`](../../doc/models/project-create-or-update.md) | Body, Required | Request of type ProjectCreateOrUpdate |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$body = ProjectCreateOrUpdateBuilder::init(
    'New Kitchen'
)
    ->estimateAmount(99.99)
    ->deadlineUtc(DateTimeHelper::fromRfc3339DateTime('2017-04-23T18:25:43.511Z'))
    ->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->updateProject(
    $xeroTenantId,
    $projectId,
    $body,
    $idempotencyKey
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Patch Project

Allows you to update a specific projects.

```php
function patchProject(
    string $xeroTenantId,
    string $projectId,
    ProjectPatch $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `body` | [`ProjectPatch`](../../doc/models/project-patch.md) | Body, Required | Update the status of an existing Project |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$body = ProjectPatchBuilder::init(
    ProjectStatus::INPROGRESS
)->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->patchProject(
    $xeroTenantId,
    $projectId,
    $body,
    $idempotencyKey
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Project Users

Allows you to retrieve the users on a projects.

```php
function getProjectUsers(string $xeroTenantId, ?int $page = 1, ?int $pageSize = 50): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `page` | `?int` | Query, Optional | set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0.<br><br>**Default**: `1` |
| `pageSize` | `?int` | Query, Optional | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500.<br><br>**Default**: `50`<br><br>**Constraints**: `>= 1`, `<= 500` |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ProjectUsers`](../../doc/models/project-users.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$page = 1;

$pageSize = 100;

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getProjectUsers(
    $xeroTenantId,
    $page,
    $pageSize
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ProjectUsers:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "pageCount": 1,
    "itemCount": 2
  },
  "items": [
    {
      "userId": "740add2a-a703-4b8a-a670-1093919c2040",
      "name": "Test User",
      "email": "test@xero.com"
    },
    {
      "userId": "00000000-0000-0000-0000-000000000000",
      "name": "API Team",
      "email": "api@xero.com"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Tasks

Allows you to retrieve a specific project

```php
function getTasks(
    string $xeroTenantId,
    string $projectId,
    ?int $page = null,
    ?int $pageSize = null,
    ?string $taskIds = null,
    ?string $chargeType = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `page` | `?int` | Query, Optional | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. |
| `pageSize` | `?int` | Query, Optional | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. |
| `taskIds` | `?string` | Query, Optional | Search for all tasks that match a comma separated list of taskIds, i.e. GET https://.../tasks?taskIds={taskID},{taskID} |
| `chargeType` | [`?string(ChargeType)`](../../doc/models/charge-type.md) | Query, Optional | - |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Tasks`](../../doc/models/tasks.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$page = 1;

$pageSize = 10;

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getTasks(
    $xeroTenantId,
    $projectId,
    $page,
    $pageSize
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Tasks:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "pageCount": 1,
    "itemCount": 1
  },
  "items": [
    {
      "name": "Demolition",
      "rate": {
        "currency": "AUD",
        "value": 20.0
      },
      "chargeType": "TIME",
      "status": "ACTIVE",
      "estimateMinutes": 12000,
      "taskId": "7be77337-feec-4458-bb1b-dbaa5a4aafce",
      "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
      "totalMinutes": 180,
      "totalAmount": {
        "currency": "AUD",
        "value": 60.0
      },
      "minutesToBeInvoiced": 180,
      "minutesInvoiced": 0,
      "nonChargeableMinutes": 0,
      "fixedMinutes": 0,
      "amountToBeInvoiced": {
        "currency": "AUD",
        "value": 60.0
      },
      "amountInvoiced": {
        "currency": "AUD",
        "value": 0.0
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Create Task

Allows you to create a specific task

```php
function createTask(
    string $xeroTenantId,
    string $projectId,
    TaskCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can create a task on a specified projectId |
| `body` | [`TaskCreateOrUpdate`](../../doc/models/task-create-or-update.md) | Body, Required | The task object you are creating |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Task`](../../doc/models/task.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$body = TaskCreateOrUpdateBuilder::init(
    'name6',
    AmountBuilder::init()
        ->currency(CurrencyCode1::AUD)
        ->value(1)
        ->build(),
    ChargeType::NON_CHARGEABLE
)->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->createTask(
    $xeroTenantId,
    $projectId,
    $body,
    $idempotencyKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Task:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "name": "Demolition",
  "rate": {
    "currency": "AUD",
    "value": 20
  },
  "chargeType": "TIME",
  "status": "ACTIVE",
  "estimateMinutes": 12000,
  "taskId": "00000000-0000-0000-0000-000000000000",
  "projectId": "00000000-0000-0000-0000-000000000000",
  "totalMinutes": 300,
  "totalAmount": {
    "currency": "AUD",
    "value": 100
  },
  "minutesToBeInvoiced": 300,
  "minutesInvoiced": 0,
  "nonChargeableMinutes": 0,
  "fixedMinutes": 0,
  "amountToBeInvoiced": {
    "currency": "AUD",
    "value": 100
  },
  "amountInvoiced": {
    "currency": "AUD",
    "value": 0
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Task

Allows you to retrieve a specific project

```php
function getTask(string $xeroTenantId, string $projectId, string $taskId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `taskId` | `string` | Template, Required | You can specify an individual task by appending the taskId to the endpoint, i.e. GET https://.../tasks/{taskID} |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Task`](../../doc/models/task.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$taskId = '0000075c-0000-0000-0000-000000000000';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getTask(
    $xeroTenantId,
    $projectId,
    $taskId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Task:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "name": "Demolition",
  "rate": {
    "currency": "AUD",
    "value": 20
  },
  "chargeType": "TIME",
  "status": "ACTIVE",
  "estimateMinutes": 12000,
  "taskId": "7be77337-feec-4458-bb1b-dbaa5a4aafce",
  "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
  "totalMinutes": 300,
  "totalAmount": {
    "currency": "AUD",
    "value": 100
  },
  "minutesToBeInvoiced": 300,
  "minutesInvoiced": 0,
  "nonChargeableMinutes": 0,
  "fixedMinutes": 0,
  "amountToBeInvoiced": {
    "currency": "AUD",
    "value": 100
  },
  "amountInvoiced": {
    "currency": "AUD",
    "value": 0
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Update Task

Allows you to update a specific task

```php
function updateTask(
    string $xeroTenantId,
    string $projectId,
    string $taskId,
    TaskCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `taskId` | `string` | Template, Required | You can specify an individual task by appending the id to the endpoint |
| `body` | [`TaskCreateOrUpdate`](../../doc/models/task-create-or-update.md) | Body, Required | The task object you are updating |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$taskId = '0000075c-0000-0000-0000-000000000000';

$body = TaskCreateOrUpdateBuilder::init(
    'name6',
    AmountBuilder::init()
        ->currency(CurrencyCode1::AUD)
        ->value(1)
        ->build(),
    ChargeType::NON_CHARGEABLE
)->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->updateTask(
    $xeroTenantId,
    $projectId,
    $taskId,
    $body,
    $idempotencyKey
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Delete Task

Allows you to delete a specific task

```php
function deleteTask(string $xeroTenantId, string $projectId, string $taskId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `taskId` | `string` | Template, Required | You can specify an individual task by appending the id to the endpoint |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$taskId = '0000075c-0000-0000-0000-000000000000';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->deleteTask(
    $xeroTenantId,
    $projectId,
    $taskId
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Time Entries

Allows you to retrieve the time entries associated with a specific project

```php
function getTimeEntries(
    string $xeroTenantId,
    string $projectId,
    ?string $userId = null,
    ?string $taskId = null,
    ?string $invoiceId = null,
    ?string $contactId = null,
    ?int $page = null,
    ?int $pageSize = null,
    ?array $states = null,
    ?bool $isChargeable = null,
    ?\DateTime $dateAfterUtc = null,
    ?\DateTime $dateBeforeUtc = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | Identifier of the project, that the task (which the time entry is logged against) belongs to. |
| `userId` | `?string` | Query, Optional | The xero user identifier of the person who logged time. |
| `taskId` | `?string` | Query, Optional | Identifier of the task that time entry is logged against. |
| `invoiceId` | `?string` | Query, Optional | Finds all time entries for this invoice. |
| `contactId` | `?string` | Query, Optional | Finds all time entries for this contact identifier. |
| `page` | `?int` | Query, Optional | Set to 1 by default. The requested number of the page in paged response - Must be a number greater than 0. |
| `pageSize` | `?int` | Query, Optional | Optional, it is set to 50 by default. The number of items to return per page in a paged response - Must be a number between 1 and 500. |
| `states` | `?(string[])` | Query, Optional | Comma-separated list of states to find. Will find all time entries that are in the status of whatever is specified. |
| `isChargeable` | `?bool` | Query, Optional | Finds all time entries which relate to tasks with the charge type `TIME` or `FIXED`. |
| `dateAfterUtc` | `?DateTime` | Query, Optional | ISO 8601 UTC date. Finds all time entries on or after this date filtered on the `dateUtc` field. |
| `dateBeforeUtc` | `?DateTime` | Query, Optional | ISO 8601 UTC date. Finds all time entries on or before this date filtered on the `dateUtc` field. |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TimeEntries`](../../doc/models/time-entries.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$page = 1;

$pageSize = 10;

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getTimeEntries(
    $xeroTenantId,
    $projectId,
    null,
    null,
    null,
    null,
    $page,
    $pageSize
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TimeEntries:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "pageCount": 1,
    "itemCount": 9
  },
  "items": [
    {
      "timeEntryId": "3cd35eca-704f-4bca-b258-236028ae8ed1",
      "userId": "740add2a-a703-4b8a-a670-1093919c2040",
      "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
      "taskId": "7be77337-feec-4458-bb1b-dbaa5a4aafce",
      "dateUtc": "2020-02-27T15:00:00Z",
      "dateEnteredUtc": "2020-02-28T03:24:29.2215641Z",
      "duration": 45,
      "description": "My description",
      "status": "ACTIVE"
    },
    {
      "timeEntryId": "00000000-0000-0000-0000-000000000000",
      "userId": "00000000-0000-0000-0000-000000000000",
      "projectId": "00000000-0000-0000-0000-000000000000",
      "taskId": "00000000-0000-0000-0000-000000000000",
      "dateUtc": "2020-02-26T15:00:00Z",
      "dateEnteredUtc": "2020-02-28T03:24:29.2215641Z",
      "duration": 30,
      "description": "My description",
      "status": "ACTIVE"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Create Time Entry

Allows you to create a specific task

```php
function createTimeEntry(
    string $xeroTenantId,
    string $projectId,
    TimeEntryCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `body` | [`TimeEntryCreateOrUpdate`](../../doc/models/time-entry-create-or-update.md) | Body, Required | The time entry object you are creating |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TimeEntry`](../../doc/models/time-entry.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$body = TimeEntryCreateOrUpdateBuilder::init(
    '00000000-0000-0000-0000-000000000000',
    '00000000-0000-0000-0000-000000000000',
    DateTimeHelper::fromRfc3339DateTimeRequired('2020-02-26T15:00:00Z'),
    30
)
    ->description('My description')
    ->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->createTimeEntry(
    $xeroTenantId,
    $projectId,
    $body,
    $idempotencyKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TimeEntry:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "timeEntryId": "c6539534-f1d2-43a6-80df-3bd1f8aca24d",
  "userId": "c6539534-f1d2-43a6-80df-3bd1f8aca24d",
  "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
  "taskId": "7be77337-feec-4458-bb1b-dbaa5a4aafce",
  "dateUtc": "2020-02-26T15:00:00Z",
  "dateEnteredUtc": "2020-02-28T20:37:42.8652832Z",
  "duration": 30,
  "description": "My description",
  "status": "ACTIVE"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Get Time Entry

Allows you to get a single time entry in a project

```php
function getTimeEntry(string $xeroTenantId, string $projectId, string $timeEntryId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `timeEntryId` | `string` | Template, Required | You can specify an individual time entry by appending the id to the endpoint |

## Requires scope

### OAuth2

`projects`, `projects.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TimeEntry`](../../doc/models/time-entry.md).

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$timeEntryId = '00000eaa-0000-0000-0000-000000000000';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->getTimeEntry(
    $xeroTenantId,
    $projectId,
    $timeEntryId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TimeEntry:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "timeEntryId": "3cd35eca-704f-4bca-b258-236028ae8ed1",
  "userId": "740add2a-a703-4b8a-a670-1093919c2040",
  "projectId": "b021e7cb-1903-4292-b48b-5b27b4271e3e",
  "taskId": "7be77337-feec-4458-bb1b-dbaa5a4aafce",
  "dateUtc": "2020-02-27T15:00:00Z",
  "dateEnteredUtc": "2020-02-21T21:41:22.2642727Z",
  "duration": 45,
  "description": "My description",
  "status": "ACTIVE"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Update Time Entry

Allows you to update time entry in a project

```php
function updateTimeEntry(
    string $xeroTenantId,
    string $projectId,
    string $timeEntryId,
    TimeEntryCreateOrUpdate $body,
    ?string $idempotencyKey = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `timeEntryId` | `string` | Template, Required | You can specify an individual time entry by appending the id to the endpoint |
| `body` | [`TimeEntryCreateOrUpdate`](../../doc/models/time-entry-create-or-update.md) | Body, Required | The time entry object you are updating |
| `idempotencyKey` | `?string` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$timeEntryId = '00000eaa-0000-0000-0000-000000000000';

$body = TimeEntryCreateOrUpdateBuilder::init(
    '00000000-0000-0000-0000-000000000000',
    '00000000-0000-0000-0000-000000000000',
    DateTimeHelper::fromRfc3339DateTimeRequired('2020-02-27T15:00:00Z'),
    45
)
    ->description('My UPDATED description')
    ->build();

$idempotencyKey = 'KEY_VALUE';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->updateTimeEntry(
    $xeroTenantId,
    $projectId,
    $timeEntryId,
    $body,
    $idempotencyKey
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |


# Delete Time Entry

Allows you to delete a specific time entry

```php
function deleteTimeEntry(string $xeroTenantId, string $projectId, string $timeEntryId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `projectId` | `string` | Template, Required | You can specify an individual project by appending the projectId to the endpoint |
| `timeEntryId` | `string` | Template, Required | You can specify an individual task by appending the id to the endpoint |

## Requires scope

### OAuth2

`projects`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$xeroTenantId = 'Xero-Tenant-Id2';

$projectId = '0000172a-0000-0000-0000-000000000000';

$timeEntryId = '00000eaa-0000-0000-0000-000000000000';

$projectApi = $client->getProjectApi();
$apiResponse = $projectApi->deleteTimeEntry(
    $xeroTenantId,
    $projectId,
    $timeEntryId
);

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
| 400 | A failed request due to validation error | [`ErrorError2Exception`](../../doc/models/error-error-2-exception.md) |

