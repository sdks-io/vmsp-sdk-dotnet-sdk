
# Charging Period

A Charging Period consists of a start timestamp and a list of possible values that influence
this period, for example: amount of energy charged this period, maximum current during this
period etc.

## Structure

`ChargingPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDateTime` | `DateTime` | Required | Start timestamp of the charging period. A period ends when the next period starts. The last period ends when the session ends. |
| `Dimensions` | [`List<CdrDimension>`](../../doc/models/cdr-dimension.md) | Required | List of relevant values for this charging period.<br><br>**Constraints**: *Minimum Items*: `1` |
| `TariffId` | `string` | Optional | Unique identifier of the Tariff that is relevant for this Charging Period. If not provided, no Tariff is relevant during this period.<br><br>**Constraints**: *Maximum Length*: `64` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

ChargingPeriod chargingPeriod = new ChargingPeriod
{
    StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Dimensions = new List<CdrDimension>
    {
        new CdrDimension
        {
            Type = CdrDimensionTypeEnum.MAXPOWER,
            Volume = 148.9,
        },
    },
    TariffId = "tariff_id0",
};
```

