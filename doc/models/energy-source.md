
# Energy Source

Key-value pairs (enum + percentage) of energy sources. All given values of all categories should add up to 100 percent.

## Structure

`EnergySource`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Source` | [`EnergySourceCategoryEnum`](../../doc/models/energy-source-category-enum.md) | Required | Categories of energy sources. |
| `Percentage` | `double` | Required | Percentage of this source (0-100) in the mix. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

EnergySource energySource = new EnergySource
{
    Source = EnergySourceCategoryEnum.WIND,
    Percentage = 222.64,
};
```

