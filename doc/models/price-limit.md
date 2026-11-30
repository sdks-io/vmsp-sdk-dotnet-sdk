
# Price Limit

Price limit with before and after taxes values.

## Structure

`PriceLimit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BeforeTaxes` | `double` | Required | Price/Cost excluding taxes. |
| `AfterTaxes` | `double?` | Optional | Price/Cost including taxes. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

PriceLimit priceLimit = new PriceLimit
{
    BeforeTaxes = 54.34,
    AfterTaxes = 200.96,
};
```

