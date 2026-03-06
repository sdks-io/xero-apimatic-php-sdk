
# Organisation

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type array.*

## Structure

`Organisation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `organisationId` | `?string` | Optional | Unique Xero identifier | getOrganisationId(): ?string | setOrganisationId(?string organisationId): void |
| `apiKey` | `?string` | Optional | Display a unique key used for Xero-to-Xero transactions | getApiKey(): ?string | setApiKey(?string apiKey): void |
| `name` | `?string` | Optional | Display name of organisation shown in Xero | getName(): ?string | setName(?string name): void |
| `legalName` | `?string` | Optional | Organisation name shown on Reports | getLegalName(): ?string | setLegalName(?string legalName): void |
| `paysTax` | `?bool` | Optional | Boolean to describe if organisation is registered with a local tax authority i.e. true, false | getPaysTax(): ?bool | setPaysTax(?bool paysTax): void |
| `version` | [`?string(Version)`](../../doc/models/version.md) | Optional | See Version Types | getVersion(): ?string | setVersion(?string version): void |
| `organisationType` | [`?string(OrganisationType)`](../../doc/models/organisation-type.md) | Optional | Organisation Type | getOrganisationType(): ?string | setOrganisationType(?string organisationType): void |
| `baseCurrency` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getBaseCurrency(): ?string | setBaseCurrency(?string baseCurrency): void |
| `countryCode` | [`?string(CountryCode)`](../../doc/models/country-code.md) | Optional | - | getCountryCode(): ?string | setCountryCode(?string countryCode): void |
| `isDemoCompany` | `?bool` | Optional | Boolean to describe if organisation is a demo company. | getIsDemoCompany(): ?bool | setIsDemoCompany(?bool isDemoCompany): void |
| `organisationStatus` | `?string` | Optional | Will be set to ACTIVE if you can connect to organisation via the Xero API | getOrganisationStatus(): ?string | setOrganisationStatus(?string organisationStatus): void |
| `registrationNumber` | `?string` | Optional | Shows for New Zealand, Australian and UK organisations | getRegistrationNumber(): ?string | setRegistrationNumber(?string registrationNumber): void |
| `employerIdentificationNumber` | `?string` | Optional | Shown if set. US Only. | getEmployerIdentificationNumber(): ?string | setEmployerIdentificationNumber(?string employerIdentificationNumber): void |
| `taxNumber` | `?string` | Optional | Shown if set. Displays in the Xero UI as Tax File Number (AU), GST Number (NZ), VAT Number (UK) and Tax ID Number (US & Global). | getTaxNumber(): ?string | setTaxNumber(?string taxNumber): void |
| `financialYearEndDay` | `?int` | Optional | Calendar day e.g. 0-31 | getFinancialYearEndDay(): ?int | setFinancialYearEndDay(?int financialYearEndDay): void |
| `financialYearEndMonth` | `?int` | Optional | Calendar Month e.g. 1-12 | getFinancialYearEndMonth(): ?int | setFinancialYearEndMonth(?int financialYearEndMonth): void |
| `salesTaxBasis` | [`?string(SalesTaxBasis)`](../../doc/models/sales-tax-basis.md) | Optional | The accounting basis used for tax returns. See Sales Tax Basis | getSalesTaxBasis(): ?string | setSalesTaxBasis(?string salesTaxBasis): void |
| `salesTaxPeriod` | [`?string(SalesTaxPeriod)`](../../doc/models/sales-tax-period.md) | Optional | The frequency with which tax returns are processed. See Sales Tax Period | getSalesTaxPeriod(): ?string | setSalesTaxPeriod(?string salesTaxPeriod): void |
| `defaultSalesTax` | `?string` | Optional | The default for LineAmountTypes on sales transactions | getDefaultSalesTax(): ?string | setDefaultSalesTax(?string defaultSalesTax): void |
| `defaultPurchasesTax` | `?string` | Optional | The default for LineAmountTypes on purchase transactions | getDefaultPurchasesTax(): ?string | setDefaultPurchasesTax(?string defaultPurchasesTax): void |
| `periodLockDate` | `?string` | Optional | Shown if set. See lock dates | getPeriodLockDate(): ?string | setPeriodLockDate(?string periodLockDate): void |
| `endOfYearLockDate` | `?string` | Optional | Shown if set. See lock dates | getEndOfYearLockDate(): ?string | setEndOfYearLockDate(?string endOfYearLockDate): void |
| `createdDateUtc` | `?string` | Optional | Timestamp when the organisation was created in Xero | getCreatedDateUtc(): ?string | setCreatedDateUtc(?string createdDateUtc): void |
| `timezone` | [`?string(TimeZone)`](../../doc/models/time-zone.md) | Optional | Timezone specifications | getTimezone(): ?string | setTimezone(?string timezone): void |
| `organisationEntityType` | [`?string(OrganisationEntityType)`](../../doc/models/organisation-entity-type.md) | Optional | Organisation Entity Type | getOrganisationEntityType(): ?string | setOrganisationEntityType(?string organisationEntityType): void |
| `shortCode` | `?string` | Optional | A unique identifier for the organisation. Potential uses. | getShortCode(): ?string | setShortCode(?string shortCode): void |
| `class` | [`?string(Class1)`](../../doc/models/class-1.md) | Optional | Organisation Classes describe which plan the Xero organisation is on (e.g. DEMO, TRIAL, PREMIUM) | getClass(): ?string | setClass(?string class): void |
| `edition` | [`?string(Edition)`](../../doc/models/edition.md) | Optional | BUSINESS or PARTNER. Partner edition organisations are sold exclusively through accounting partners and have restricted functionality (e.g. no access to invoicing) | getEdition(): ?string | setEdition(?string edition): void |
| `lineOfBusiness` | `?string` | Optional | Description of business type as defined in Organisation settings | getLineOfBusiness(): ?string | setLineOfBusiness(?string lineOfBusiness): void |
| `addresses` | [`?(AddressForOrganisation[])`](../../doc/models/address-for-organisation.md) | Optional | Address details for organisation – see Addresses | getAddresses(): ?array | setAddresses(?array addresses): void |
| `phones` | [`?(Phone[])`](../../doc/models/phone.md) | Optional | Phones details for organisation – see Phones | getPhones(): ?array | setPhones(?array phones): void |
| `externalLinks` | [`?(ExternalLink[])`](../../doc/models/external-link.md) | Optional | Organisation profile links for popular services such as Facebook,Twitter, GooglePlus and LinkedIn. You can also add link to your website here. Shown if Organisation settings  is updated in Xero. See ExternalLinks below | getExternalLinks(): ?array | setExternalLinks(?array externalLinks): void |
| `paymentTerms` | [`?PaymentTerm`](../../doc/models/payment-term.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) | getPaymentTerms(): ?PaymentTerm | setPaymentTerms(?PaymentTerm paymentTerms): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "OrganisationID": "8be9db36-3598-4755-ba5c-c2dbc8c4a7a2",
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "APIKey": "APIKey0",
  "Name": "Name8",
  "LegalName": "LegalName4",
  "PaysTax": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

