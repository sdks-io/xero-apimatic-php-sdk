
# Setting

*This model accepts additional fields of type array.*

## Structure

`Setting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assetNumberPrefix` | `?string` | Optional | The prefix used for fixed asset numbers (“FA-” by default) | getAssetNumberPrefix(): ?string | setAssetNumberPrefix(?string assetNumberPrefix): void |
| `assetNumberSequence` | `?string` | Optional | The next available sequence number | getAssetNumberSequence(): ?string | setAssetNumberSequence(?string assetNumberSequence): void |
| `assetStartDate` | `?DateTime` | Optional | The date depreciation calculations started on registered fixed assets in Xero | getAssetStartDate(): ?\DateTime | setAssetStartDate(?\DateTime assetStartDate): void |
| `lastDepreciationDate` | `?DateTime` | Optional | The last depreciation date | getLastDepreciationDate(): ?\DateTime | setLastDepreciationDate(?\DateTime lastDepreciationDate): void |
| `defaultGainOnDisposalAccountId` | `?string` | Optional | Default account that gains are posted to | getDefaultGainOnDisposalAccountId(): ?string | setDefaultGainOnDisposalAccountId(?string defaultGainOnDisposalAccountId): void |
| `defaultLossOnDisposalAccountId` | `?string` | Optional | Default account that losses are posted to | getDefaultLossOnDisposalAccountId(): ?string | setDefaultLossOnDisposalAccountId(?string defaultLossOnDisposalAccountId): void |
| `defaultCapitalGainOnDisposalAccountId` | `?string` | Optional | Default account that capital gains are posted to | getDefaultCapitalGainOnDisposalAccountId(): ?string | setDefaultCapitalGainOnDisposalAccountId(?string defaultCapitalGainOnDisposalAccountId): void |
| `optInForTax` | `?bool` | Optional | opt in for tax calculation | getOptInForTax(): ?bool | setOptInForTax(?bool optInForTax): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "assetNumberPrefix": "FA-",
  "assetNumberSequence": "0022",
  "assetStartDate": "07/31/2015 00:00:00",
  "lastDepreciationDate": "07/01/2015 00:00:00",
  "defaultGainOnDisposalAccountId": "346ddb97-739a-4274-b43b-66aa3218d17c",
  "defaultLossOnDisposalAccountId": "1b798541-24e2-4855-9309-c023a0b576f3",
  "defaultCapitalGainOnDisposalAccountId": "6d6a0bdb-e118-45d8-a023-2ad617ec1cb7",
  "optInForTax": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

