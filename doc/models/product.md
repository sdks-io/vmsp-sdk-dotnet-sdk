
# Product

List of subscription products associated with the user account.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ServiceProductId` | `string` | Required | Unique identifier for the service product. |
| `ServiceName` | `string` | Required | Name of the service. |
| `ServiceProviderName` | `string` | Required | Name of the service provider. |
| `SubscribedOn` | `DateTime` | Required | Timestamp when the service was subscribed to. |
| `SubscriptionValidUpto` | `DateTime?` | Optional | Date until which the subscription is valid. |
| `SubscriptionNextPayment` | `DateTime?` | Optional | Date of the next payment. |
| `SubscriptionFee` | `double?` | Optional | Subscription fee amount. |
| `Currency` | `string` | Optional | Currency code (ISO 4217). |
| `SubscriptionRenewalCadence` | [`SubscriptionRenewalCadenceEnum?`](../../doc/models/subscription-renewal-cadence-enum.md) | Optional | Subscription renewal frequency. |
| `Discount` | `double` | Required | Discount value associated with the product. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Globalization;

Product product = new Product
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
};
```

