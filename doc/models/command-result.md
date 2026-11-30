
# Command Result

Result of the command request as sent by the Charge Point to the CPO,
forwarded to the eMSP.

## Structure

`CommandResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Result` | [`CommandResultTypeEnum`](../../doc/models/command-result-type-enum.md) | Required | Result of the command that was sent to the Charge Point. |
| `Message` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable description of the reason (if one can be provided), multiple languages can be provided. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

CommandResult commandResult = new CommandResult
{
    Result = CommandResultTypeEnum.REJECTED,
    Message = new List<DisplayText>
    {
        new DisplayText
        {
            Language = "language2",
            Text = "text0",
        },
    },
};
```

