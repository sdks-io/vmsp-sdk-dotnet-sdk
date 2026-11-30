
# Price

Price information with tax details.

## Structure

`Price`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BeforeTaxes` | `double` | Required | Price/Cost excluding taxes. |
| `Taxes` | [`List<TaxAmount>`](../../doc/models/tax-amount.md) | Optional | All taxes that are applicable to this price and relevant to the receiver of the Session or CDR. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

Price price = new Price
{
    BeforeTaxes = 183.82,
    Taxes = new List<TaxAmount>
    {
        new TaxAmount
        {
            Name = "name0",
            Amount = 37.12,
            AccountNumber = "account_number0",
            Percentage = 98.08,
        },
        new TaxAmount
        {
            Name = "name0",
            Amount = 37.12,
            AccountNumber = "account_number0",
            Percentage = 98.08,
        },
    },
};
```

