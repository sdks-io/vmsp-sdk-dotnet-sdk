
# Status Schedule

This type is used to schedule status periods in the future. The eMSP can provide this information to the EV user for trip planning purposes. A period MAY have no end.

## Structure

`StatusSchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PeriodBegin` | `DateTime` | Required | Begin of the scheduled period. |
| `PeriodEnd` | `DateTime?` | Optional | End of the scheduled period, if known. |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Globalization;

StatusSchedule statusSchedule = new StatusSchedule
{
    PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Status = StatusEnum.RESERVED,
    PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};
```

