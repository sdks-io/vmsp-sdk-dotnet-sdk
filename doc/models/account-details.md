
# Account Details

## Structure

`AccountDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountId` | `string` | Required | Unique identifier for the account |
| `AccountState` | [`AccountStateEnum`](../../doc/models/account-state-enum.md) | Required | Current state of the account:<br><br>* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step<br>* ACTIVE: user creation fully finished, e.g. also payment method added<br>* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired) |
| `AccountStateReason` | [`AccountStateReasonEnum?`](../../doc/models/account-state-reason-enum.md) | Optional | Reason for the current account state:<br><br>* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904<br>* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900<br>* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903<br>* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906<br>* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907<br>* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908<br>* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910<br><br>The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING) |
| `Products` | [`List<Product>`](../../doc/models/product.md) | Required | - |
| `Benefits` | [`List<Benefit>`](../../doc/models/benefit.md) | Optional | - |
| `Emaids` | [`List<Emaid>`](../../doc/models/emaid.md) | Optional | - |
| `CreatedAt` | `DateTime` | Required | Timestamp when the account was created. |
| `UpdatedAt` | `DateTime` | Required | Timestamp when the account was last updated. In initial account creation, same as created_at. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

AccountDetails accountDetails = new AccountDetails
{
    AccountId = "account_id8",
    AccountState = AccountStateEnum.PENDING,
    Products = new List<Product>
    {
        new Product
        {
            ServiceProductId = "ionna-premium",
            ServiceName = "IONNA Premium",
            ServiceProviderName = "ChargingNetwork",
            SubscribedOn = DateTime.ParseExact("2026-01-01T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Discount = 10,
            SubscriptionValidUpto = DateTime.ParseExact("2026-12-31T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            SubscriptionNextPayment = DateTime.ParseExact("2026-12-31T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            SubscriptionFee = 50,
            Currency = "USD",
            SubscriptionRenewalCadence = SubscriptionRenewalCadenceEnum.NORENEWAL,
        },
    },
    CreatedAt = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    UpdatedAt = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    AccountStateReason = AccountStateReasonEnum.PAYMENTMETHODCARDEXPIRED,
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
};
```

