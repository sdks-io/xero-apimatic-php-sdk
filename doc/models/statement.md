
# Statement

*This model accepts additional fields of type array.*

## Structure

`Statement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | GUID used to identify the Statement. | getId(): ?string | setId(?string id): void |
| `feedConnectionId` | `?string` | Optional | The Xero generated feed connection Id that identifies the Xero Bank Account Container into which the statement should be delivered. This is obtained by calling GET FeedConnections. | getFeedConnectionId(): ?string | setFeedConnectionId(?string feedConnectionId): void |
| `status` | [`?string(Status110)`](../../doc/models/status-110.md) | Optional | Current status of statements | getStatus(): ?string | setStatus(?string status): void |
| `startDate` | `?DateTime` | Optional | Opening balance date (can be no older than one year from the current date) ISO-8601 YYYY-MM-DD | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | Closing balance date ISO-8601 YYYY-MM-DD | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `startBalance` | [`?StartBalance`](../../doc/models/start-balance.md) | Optional | The starting balance of the statement | getStartBalance(): ?StartBalance | setStartBalance(?StartBalance startBalance): void |
| `endBalance` | [`?EndBalance`](../../doc/models/end-balance.md) | Optional | The StartBalance plus all the Statement Line Amounts should be equal to the EndBalance Amount. | getEndBalance(): ?EndBalance | setEndBalance(?EndBalance endBalance): void |
| `statementLines` | [`?(StatementLine[])`](../../doc/models/statement-line.md) | Optional | - | getStatementLines(): ?array | setStatementLines(?array statementLines): void |
| `errors` | [`?(Error2[])`](../../doc/models/error-2.md) | Optional | - | getErrors(): ?array | setErrors(?array errors): void |
| `statementLineCount` | `?int` | Optional | - | getStatementLineCount(): ?int | setStatementLineCount(?int statementLineCount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "ba4f3127-5e46-427d-80ea-dea2fcd26afe",
  "feedConnectionId": "87cb0dc8-fa32-409c-b622-19f8de8dcc83",
  "status": "PENDING",
  "startDate": "2018-07-27",
  "endDate": "2018-07-27",
  "statementLineCount": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

