
# Command Response 1

Response data object or list of objects.

## Structure

`CommandResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Result` | [`CommandResponseTypeEnum`](../../doc/models/command-response-type-enum.md) | Required | Response to the command request from the eMSP to the CPO. |
| `Timeout` | `int` | Required | Timeout for this command in seconds. When the Result is not received within this timeout, the eMSP can assume that the message might never be sent. |
| `Message` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable description of the result (if one can be provided), multiple languages can be provided. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

CommandResponse1 commandResponse1 = new CommandResponse1
{
    Result = CommandResponseTypeEnum.ACCEPTED,
    Timeout = 2,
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
    },
};
```

