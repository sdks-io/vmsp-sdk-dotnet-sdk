
# Hours

Opening and access hours of the location.

## Structure

`Hours`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Twentyfourseven` | `bool` | Required | True to represent 24 hours a day and 7 days a week, except the given exceptions. |
| `RegularHours` | [`List<RegularHours>`](../../doc/models/regular-hours.md) | Optional | Regular hours, weekday-based. Only to be used if twentyfourseven=false, then this field needs to contain at least one RegularHours object. |
| `ExceptionalOpenings` | [`List<ExceptionalPeriod>`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is operating/accessible. Additional to regular_hours. May overlap regular rules. |
| `ExceptionalClosings` | [`List<ExceptionalPeriod>`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is not operating/accessible. Overwriting regular_hours and exceptional_openings. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

Hours hours = new Hours
{
    Twentyfourseven = false,
    RegularHours = new List<RegularHours>
    {
        new RegularHours
        {
            Weekday = 7,
            PeriodBegin = "period_begin4",
            PeriodEnd = "period_end4",
        },
        new RegularHours
        {
            Weekday = 7,
            PeriodBegin = "period_begin4",
            PeriodEnd = "period_end4",
        },
        new RegularHours
        {
            Weekday = 7,
            PeriodBegin = "period_begin4",
            PeriodEnd = "period_end4",
        },
    },
    ExceptionalOpenings = new List<ExceptionalPeriod>
    {
        new ExceptionalPeriod
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
    },
    ExceptionalClosings = new List<ExceptionalPeriod>
    {
        new ExceptionalPeriod
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
        new ExceptionalPeriod
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
        new ExceptionalPeriod
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
    },
};
```

