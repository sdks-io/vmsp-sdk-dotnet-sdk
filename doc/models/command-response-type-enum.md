
# Command Response Type Enum

Response to the command request from the eMSP to the CPO.

## Enumeration

`CommandResponseTypeEnum`

## Fields

| Name |
|  --- |
| `NOTSUPPORTED` |
| `REJECTED` |
| `ACCEPTED` |
| `UNKNOWNSESSION` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

CommandResponseTypeEnum commandResponseType = CommandResponseTypeEnum.ACCEPTED;
```

