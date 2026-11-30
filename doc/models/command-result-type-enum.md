
# Command Result Type Enum

Result of the command that was sent to the Charge Point.

## Enumeration

`CommandResultTypeEnum`

## Fields

| Name |
|  --- |
| `ACCEPTED` |
| `CANCELEDRESERVATION` |
| `EVSEOCCUPIED` |
| `EVSEINOPERATIVE` |
| `FAILED` |
| `NOTSUPPORTED` |
| `REJECTED` |
| `TIMEOUT` |
| `UNKNOWNRESERVATION` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

CommandResultTypeEnum commandResultType = CommandResultTypeEnum.NOTSUPPORTED;
```

