
# Environmental Impact

Amount of waste produced/emitted per kWh.

## Structure

`EnvironmentalImpact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Category` | [`EnvironmentalImpactCategoryEnum`](../../doc/models/environmental-impact-category-enum.md) | Required | Categories of environmental impact values. |
| `Amount` | `double` | Required | Amount of this portion in g/kWh. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

EnvironmentalImpact environmentalImpact = new EnvironmentalImpact
{
    Category = EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
    Amount = 4.6,
};
```

