
# Payment Service

Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)

*This model accepts additional fields of type array.*

## Structure

`PaymentService`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentServiceId` | `?string` | Optional | Xero identifier | getPaymentServiceId(): ?string | setPaymentServiceId(?string paymentServiceId): void |
| `paymentServiceName` | `?string` | Optional | Name of payment service | getPaymentServiceName(): ?string | setPaymentServiceName(?string paymentServiceName): void |
| `paymentServiceUrl` | `?string` | Optional | The custom payment URL | getPaymentServiceUrl(): ?string | setPaymentServiceUrl(?string paymentServiceUrl): void |
| `payNowText` | `?string` | Optional | The text displayed on the Pay Now button in Xero Online Invoicing. If this is not set it will default to Pay by credit card | getPayNowText(): ?string | setPayNowText(?string payNowText): void |
| `paymentServiceType` | `?string` | Optional | This will always be CUSTOM for payment services created via the API. | getPaymentServiceType(): ?string | setPaymentServiceType(?string paymentServiceType): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "PaymentServiceID": "0000261e-0000-0000-0000-000000000000",
  "PaymentServiceName": "PaymentServiceName8",
  "PaymentServiceUrl": "PaymentServiceUrl8",
  "PayNowText": "PayNowText2",
  "PaymentServiceType": "PaymentServiceType8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

