
# Contact

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type array.*

## Structure

`Contact`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `contactId` | `?string` | Optional | Xero identifier | getContactId(): ?string | setContactId(?string contactId): void |
| `mergedToContactId` | `?string` | Optional | ID for the destination of a merged contact. Only returned when using paging or when fetching a contact by ContactId or ContactNumber. | getMergedToContactId(): ?string | setMergedToContactId(?string mergedToContactId): void |
| `contactNumber` | `?string` | Optional | This can be updated via the API only i.e. This field is read only on the Xero contact screen, used to identify contacts in external systems (max length = 50). If the Contact Number is used, this is displayed as Contact Code in the Contacts UI in Xero.<br><br>**Constraints**: *Maximum Length*: `50` | getContactNumber(): ?string | setContactNumber(?string contactNumber): void |
| `accountNumber` | `?string` | Optional | A user defined account number. This can be updated via the API and the Xero UI (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` | getAccountNumber(): ?string | setAccountNumber(?string accountNumber): void |
| `contactStatus` | [`?string(ContactStatus)`](../../doc/models/contact-status.md) | Optional | Current status of a contact – see contact status types | getContactStatus(): ?string | setContactStatus(?string contactStatus): void |
| `name` | `?string` | Optional | Full name of contact/organisation (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getName(): ?string | setName(?string name): void |
| `firstName` | `?string` | Optional | First name of contact person (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | Last name of contact person (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getLastName(): ?string | setLastName(?string lastName): void |
| `companyNumber` | `?string` | Optional | Company registration number (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` | getCompanyNumber(): ?string | setCompanyNumber(?string companyNumber): void |
| `emailAddress` | `?string` | Optional | Email address of contact person (umlauts not supported) (max length  = 255)<br><br>**Constraints**: *Maximum Length*: `255` | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `contactPersons` | [`?(ContactPerson[])`](../../doc/models/contact-person.md) | Optional | See contact persons | getContactPersons(): ?array | setContactPersons(?array contactPersons): void |
| `bankAccountDetails` | `?string` | Optional | Bank account number of contact | getBankAccountDetails(): ?string | setBankAccountDetails(?string bankAccountDetails): void |
| `taxNumber` | `?string` | Optional | Tax number of contact – this is also known as the ABN (Australia), GST Number (New Zealand), VAT Number (UK) or Tax ID Number (US and global) in the Xero UI depending on which regionalized version of Xero you are using (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` | getTaxNumber(): ?string | setTaxNumber(?string taxNumber): void |
| `taxNumberType` | [`?string(TaxNumberType)`](../../doc/models/tax-number-type.md) | Optional | Identifier of the regional type of tax number, such as US, UK, or other regional tax identifiers | getTaxNumberType(): ?string | setTaxNumberType(?string taxNumberType): void |
| `accountsReceivableTaxType` | `?string` | Optional | The tax type from TaxRates | getAccountsReceivableTaxType(): ?string | setAccountsReceivableTaxType(?string accountsReceivableTaxType): void |
| `accountsPayableTaxType` | `?string` | Optional | The tax type from TaxRates | getAccountsPayableTaxType(): ?string | setAccountsPayableTaxType(?string accountsPayableTaxType): void |
| `addresses` | [`?(Address[])`](../../doc/models/address.md) | Optional | Store certain address types for a contact – see address types | getAddresses(): ?array | setAddresses(?array addresses): void |
| `phones` | [`?(Phone[])`](../../doc/models/phone.md) | Optional | Store certain phone types for a contact – see phone types | getPhones(): ?array | setPhones(?array phones): void |
| `isSupplier` | `?bool` | Optional | true or false – Boolean that describes if a contact that has any AP  invoices entered against them. Cannot be set via PUT or POST – it is automatically set when an accounts payable invoice is generated against this contact. | getIsSupplier(): ?bool | setIsSupplier(?bool isSupplier): void |
| `isCustomer` | `?bool` | Optional | true or false – Boolean that describes if a contact has any AR invoices entered against them. Cannot be set via PUT or POST – it is automatically set when an accounts receivable invoice is generated against this contact. | getIsCustomer(): ?bool | setIsCustomer(?bool isCustomer): void |
| `salesDefaultLineAmountType` | [`?string(SalesDefaultLineAmountType)`](../../doc/models/sales-default-line-amount-type.md) | Optional | The default sales line amount type for a contact. Only available when summaryOnly parameter or paging is used, or when fetch by ContactId or ContactNumber. | getSalesDefaultLineAmountType(): ?string | setSalesDefaultLineAmountType(?string salesDefaultLineAmountType): void |
| `purchasesDefaultLineAmountType` | [`?string(PurchasesDefaultLineAmountType)`](../../doc/models/purchases-default-line-amount-type.md) | Optional | The default purchases line amount type for a contact Only available when summaryOnly parameter or paging is used, or when fetch by ContactId or ContactNumber. | getPurchasesDefaultLineAmountType(): ?string | setPurchasesDefaultLineAmountType(?string purchasesDefaultLineAmountType): void |
| `defaultCurrency` | [`?string(CurrencyCode)`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes | getDefaultCurrency(): ?string | setDefaultCurrency(?string defaultCurrency): void |
| `xeroNetworkKey` | `?string` | Optional | Store XeroNetworkKey for contacts. | getXeroNetworkKey(): ?string | setXeroNetworkKey(?string xeroNetworkKey): void |
| `salesDefaultAccountCode` | `?string` | Optional | The default sales account code for contacts | getSalesDefaultAccountCode(): ?string | setSalesDefaultAccountCode(?string salesDefaultAccountCode): void |
| `purchasesDefaultAccountCode` | `?string` | Optional | The default purchases account code for contacts | getPurchasesDefaultAccountCode(): ?string | setPurchasesDefaultAccountCode(?string purchasesDefaultAccountCode): void |
| `salesTrackingCategories` | [`?(SalesTrackingCategory[])`](../../doc/models/sales-tracking-category.md) | Optional | The default sales tracking categories for contacts | getSalesTrackingCategories(): ?array | setSalesTrackingCategories(?array salesTrackingCategories): void |
| `purchasesTrackingCategories` | [`?(SalesTrackingCategory[])`](../../doc/models/sales-tracking-category.md) | Optional | The default purchases tracking categories for contacts | getPurchasesTrackingCategories(): ?array | setPurchasesTrackingCategories(?array purchasesTrackingCategories): void |
| `trackingCategoryName` | `?string` | Optional | The name of the Tracking Category assigned to the contact under SalesTrackingCategories and PurchasesTrackingCategories | getTrackingCategoryName(): ?string | setTrackingCategoryName(?string trackingCategoryName): void |
| `trackingCategoryOption` | `?string` | Optional | The name of the Tracking Option assigned to the contact under SalesTrackingCategories and PurchasesTrackingCategories | getTrackingCategoryOption(): ?string | setTrackingCategoryOption(?string trackingCategoryOption): void |
| `paymentTerms` | [`?PaymentTerm`](../../doc/models/payment-term.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) | getPaymentTerms(): ?PaymentTerm | setPaymentTerms(?PaymentTerm paymentTerms): void |
| `updatedDateUtc` | `?string` | Optional | UTC timestamp of last update to contact | getUpdatedDateUtc(): ?string | setUpdatedDateUtc(?string updatedDateUtc): void |
| `contactGroups` | [`?(ContactGroup[])`](../../doc/models/contact-group.md) | Optional | Displays which contact groups a contact is included in | getContactGroups(): ?array | setContactGroups(?array contactGroups): void |
| `website` | `?string` | Optional | Website address for contact (read only) | getWebsite(): ?string | setWebsite(?string website): void |
| `brandingTheme` | [`?BrandingTheme`](../../doc/models/branding-theme.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/) | getBrandingTheme(): ?BrandingTheme | setBrandingTheme(?BrandingTheme brandingTheme): void |
| `batchPayments` | [`?BatchPaymentDetails`](../../doc/models/batch-payment-details.md) | Optional | Bank details for use on a batch payment stored with each contact<br><br>Find out more here: [http://developer.xero.com/documentation/api/Contact/](http://developer.xero.com/documentation/api/Contact/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/Contact/](http://developer.xero.com/documentation/api/Contact/) | getBatchPayments(): ?BatchPaymentDetails | setBatchPayments(?BatchPaymentDetails batchPayments): void |
| `discount` | `?float` | Optional | The default discount rate for the contact (read only) | getDiscount(): ?float | setDiscount(?float discount): void |
| `balances` | [`?Balances`](../../doc/models/balances.md) | Optional | The raw AccountsReceivable(sales invoices) and AccountsPayable(bills) outstanding and overdue amounts, not converted to base currency (read only) | getBalances(): ?Balances | setBalances(?Balances balances): void |
| `attachments` | [`?(Attachment[])`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API | getAttachments(): ?array | setAttachments(?array attachments): void |
| `hasAttachments` | `?bool` | Optional | A boolean to indicate if a contact has an attachment<br><br>**Default**: `false` | getHasAttachments(): ?bool | setHasAttachments(?bool hasAttachments): void |
| `validationErrors` | [`?(ValidationError[])`](../../doc/models/validation-error.md) | Optional | Displays validation errors returned from the API | getValidationErrors(): ?array | setValidationErrors(?array validationErrors): void |
| `hasValidationErrors` | `?bool` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` | getHasValidationErrors(): ?bool | setHasValidationErrors(?bool hasValidationErrors): void |
| `statusAttributeString` | `?string` | Optional | Status of object | getStatusAttributeString(): ?string | setStatusAttributeString(?string statusAttributeString): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
  "HasValidationErrors": false,
  "ContactID": "000004b2-0000-0000-0000-000000000000",
  "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
  "ContactNumber": "ContactNumber6",
  "AccountNumber": "AccountNumber2",
  "ContactStatus": "ARCHIVED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

