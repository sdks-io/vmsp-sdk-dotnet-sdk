
# Benefit

## Structure

`Benefit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BenefitId` | `string` | Required | Unique identifier for the benefit. |
| `BenefitType` | `string` | Required, Constant | Type of benefit.<br><br>**Value**: `"WALLET"` |
| `BenefitUnit` | `string` | Required, Constant | Unit of the benefit.<br><br>**Value**: `"CREDIT"` |
| `Name` | `string` | Required | Name of the benefit. |
| `Currency` | `string` | Optional | Currency code, ISO4217. |
| `Priority` | `int` | Required | Priority level of the benefit. |
| `CposIncluded` | `List<string>` | Optional | List of CPO IDs that are included for this benefit. If specified, only these CPOs are eligible. If not specified along with cpos_excluded, all CPOs are included. |
| `CposExcluded` | `List<string>` | Optional | List of CPO IDs that are excluded from this benefit. If specified, all CPOs except these are eligible. |
| `InitialValue` | `double?` | Optional | Initial credit value assigned to the benefit, if applicable. |
| `RemainingValue` | `double?` | Optional | Remaining credit value associated with the benefit, reflecting what is left for the customer to use. |
| `ActivatedOn` | `DateTime` | Required | Date when the benefit was activated for the customer in ISO 8601 format. |
| `ExpiresOn` | `DateTime` | Required | Expiration date of the benefit, indicating until when it remains valid in ISO 8601 format. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

Benefit benefit = new Benefit
{
    BenefitId = "ionna-wallet",
    BenefitType = "WALLET",
    BenefitUnit = "CREDIT",
    Name = "IONNA wallet",
    Priority = 1,
    ActivatedOn = DateTime.ParseExact("2026-01-01T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ExpiresOn = DateTime.ParseExact("2026-12-31T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Currency = "USD",
    CposIncluded = new List<string>
    {
        "ION",
    },
    CposExcluded = new List<string>
    {
        "TSL",
    },
    InitialValue = 300,
    RemainingValue = 250,
};
```

