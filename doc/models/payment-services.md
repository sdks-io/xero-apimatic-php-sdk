
# Payment Services

*This model accepts additional fields of type array.*

## Structure

`PaymentServices`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentServices` | [`?(PaymentService[])`](../../doc/models/payment-service.md) | Optional | - | getPaymentServices(): ?array | setPaymentServices(?array paymentServices): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "PaymentServices": [
    {
      "PaymentServiceID": "00000ed4-0000-0000-0000-000000000000",
      "PaymentServiceName": "PaymentServiceName4",
      "PaymentServiceUrl": "PaymentServiceUrl0",
      "PayNowText": "PayNowText4",
      "PaymentServiceType": "PaymentServiceType4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

