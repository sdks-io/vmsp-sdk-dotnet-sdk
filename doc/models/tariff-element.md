
# Tariff Element

A Tariff Element is a group of Price Components that share a set of restrictions under
which they apply. That the Price Components share the same restrictions does not mean that
at any time, they either all apply or all do not apply. Applicable Price Components are
looked up separately for each dimension.

## Structure

`TariffElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PriceComponents` | [`List<PriceComponent>`](../../doc/models/price-component.md) | Required | List of Price Components that each describe how a certain dimension is priced.<br><br>**Constraints**: *Minimum Items*: `1` |
| `Restrictions` | [`TariffRestrictions`](../../doc/models/tariff-restrictions.md) | Optional | A TariffRestrictions object describes if and when a Tariff Element becomes active or<br>inactive during a Charging Session. These restrictions are not to be interpreted as making<br>the Tariff Element applicable or not applicable for the entire Charging Session. When more<br>than one restriction is set, they are to be treated as a logical AND. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

TariffElement tariffElement = new TariffElement
{
    PriceComponents = new List<PriceComponent>
    {
        new PriceComponent
        {
            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
            Price = 107.9,
            StepSize = 52,
            Vat = 186.46,
        },
    },
    Restrictions = new TariffRestrictions
    {
        StartTime = "start_time2",
        EndTime = "end_time6",
        StartDate = "start_date2",
        EndDate = "end_date4",
        MinKwh = 49.54,
    },
};
```

