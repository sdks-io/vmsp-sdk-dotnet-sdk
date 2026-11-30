
# Energy Mix

This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff.

## Structure

`EnergyMix`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsGreenEnergy` | `bool` | Required | True if 100% from regenerative sources. (CO2 and nuclear waste is zero) |
| `EnergySources` | [`List<EnergySource>`](../../doc/models/energy-source.md) | Optional | Key-value pairs (enum + percentage) of energy sources of this location's tariff. |
| `EnvironImpact` | [`List<EnvironmentalImpact>`](../../doc/models/environmental-impact.md) | Optional | Key-value pairs (enum + percentage) of nuclear waste and CO2 exhaust of this location's tariff. |
| `SupplierName` | `string` | Optional | Name of the energy supplier, delivering the energy for this location or tariff.<br><br>**Constraints**: *Maximum Length*: `64` |
| `EnergyProductName` | `string` | Optional | Name of the energy supplier's product/tariff plan used at this location.<br><br>**Constraints**: *Maximum Length*: `64` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

EnergyMix energyMix = new EnergyMix
{
    IsGreenEnergy = false,
    EnergySources = new List<EnergySource>
    {
        new EnergySource
        {
            Source = EnergySourceCategoryEnum.COAL,
            Percentage = 123.6,
        },
        new EnergySource
        {
            Source = EnergySourceCategoryEnum.COAL,
            Percentage = 123.6,
        },
    },
    EnvironImpact = new List<EnvironmentalImpact>
    {
        new EnvironmentalImpact
        {
            Category = EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
            Amount = 199.06,
        },
        new EnvironmentalImpact
        {
            Category = EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
            Amount = 199.06,
        },
    },
    SupplierName = "supplier_name4",
    EnergyProductName = "energy_product_name8",
};
```

