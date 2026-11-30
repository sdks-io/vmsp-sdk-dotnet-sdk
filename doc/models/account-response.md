
# Account Response

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`AccountDetails2`](../../doc/models/account-details-2.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

AccountResponse accountResponse = new AccountResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message4",
    Data = new AccountDetails2
    {
        AccountId = "account_id2",
        AccountState = AccountStateEnum.PENDING,
        Products = new List<Product>
        {
            new Product
            {
                ServiceProductId = "service_product_id4",
                ServiceName = "service_name8",
                ServiceProviderName = "service_provider_name0",
                SubscribedOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                Discount = 166.88,
                SubscriptionValidUpto = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                SubscriptionNextPayment = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                SubscriptionFee = 35.3,
                Currency = "currency8",
                SubscriptionRenewalCadence = SubscriptionRenewalCadenceEnum.QUARTERLY,
            },
        },
        CreatedAt = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
            provider: CultureInfo.InvariantCulture,
            DateTimeStyles.RoundtripKind),
        UpdatedAt = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
            provider: CultureInfo.InvariantCulture,
            DateTimeStyles.RoundtripKind),
        AccountStateReason = AccountStateReasonEnum.USERPENDINGDELETION,
        Benefits = new List<Benefit>
        {
            new Benefit
            {
                BenefitId = "benefit_id6",
                BenefitType = "benefit_type4",
                BenefitUnit = "benefit_unit6",
                Name = "name4",
                Priority = 128,
                ActivatedOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                ExpiresOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                Currency = "currency4",
                CposIncluded = new List<string>
                {
                    "cpos_included8",
                    "cpos_included9",
                },
                CposExcluded = new List<string>
                {
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0",
                },
                InitialValue = 115.72,
                RemainingValue = 51.92,
            },
            new Benefit
            {
                BenefitId = "benefit_id6",
                BenefitType = "benefit_type4",
                BenefitUnit = "benefit_unit6",
                Name = "name4",
                Priority = 128,
                ActivatedOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                ExpiresOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                Currency = "currency4",
                CposIncluded = new List<string>
                {
                    "cpos_included8",
                    "cpos_included9",
                },
                CposExcluded = new List<string>
                {
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0",
                },
                InitialValue = 115.72,
                RemainingValue = 51.92,
            },
            new Benefit
            {
                BenefitId = "benefit_id6",
                BenefitType = "benefit_type4",
                BenefitUnit = "benefit_unit6",
                Name = "name4",
                Priority = 128,
                ActivatedOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                ExpiresOn = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                Currency = "currency4",
                CposIncluded = new List<string>
                {
                    "cpos_included8",
                    "cpos_included9",
                },
                CposExcluded = new List<string>
                {
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0",
                },
                InitialValue = 115.72,
                RemainingValue = 51.92,
            },
        },
        Emaids = new List<Emaid>
        {
            new Emaid
            {
                EmaidProp = "emaid0",
                TypeOfEmaid = TypeOfEmaidEnum.APP,
                Status = Status2Enum.ACTIVE,
                Vin = "vin4",
                Pcid = "pcid8",
                PkiContractStartDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
                PkiContractEndDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                    provider: CultureInfo.InvariantCulture,
                    DateTimeStyles.RoundtripKind),
            },
        },
    },
};
```

