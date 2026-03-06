
# Report Row

*This model accepts additional fields of type array.*

## Structure

`ReportRow`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `rowType` | [`?string(RowType)`](../../doc/models/row-type.md) | Optional | - | getRowType(): ?string | setRowType(?string rowType): void |
| `title` | `?string` | Optional | - | getTitle(): ?string | setTitle(?string title): void |
| `cells` | [`?(ReportCell[])`](../../doc/models/report-cell.md) | Optional | - | getCells(): ?array | setCells(?array cells): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "RowType": "Row",
  "Title": "Title4",
  "Cells": [
    {
      "Value": "Value0",
      "Attributes": [
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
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
    },
    {
      "Value": "Value0",
      "Attributes": [
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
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
    },
    {
      "Value": "Value0",
      "Attributes": [
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "Id": "Id4",
          "Value": "Value6",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

