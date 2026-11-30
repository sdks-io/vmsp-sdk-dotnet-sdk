
# Exceptional Period

Specifies one exceptional period for opening or access hours.

## Structure

`ExceptionalPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PeriodBegin` | `DateTime` | Required | Begin of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |
| `PeriodEnd` | `DateTime` | Required | End of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Globalization;

ExceptionalPeriod exceptionalPeriod = new ExceptionalPeriod
{
    PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};
```

