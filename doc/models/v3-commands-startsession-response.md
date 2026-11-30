
# V3 Commands STARTSESSION Response

## Structure

`V3CommandsSTARTSESSIONResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`CommandResponse1`](../../doc/models/command-response-1.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

V3CommandsSTARTSESSIONResponse v3CommandsSTARTSESSIONResponse = new V3CommandsSTARTSESSIONResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message8",
    Data = new CommandResponse1
    {
        Result = CommandResponseTypeEnum.ACCEPTED,
        Timeout = 58,
        Message = new List<DisplayText>
        {
            new DisplayText
            {
                Language = "language2",
                Text = "text0",
            },
            new DisplayText
            {
                Language = "language2",
                Text = "text0",
            },
            new DisplayText
            {
                Language = "language2",
                Text = "text0",
            },
        },
    },
};
```

