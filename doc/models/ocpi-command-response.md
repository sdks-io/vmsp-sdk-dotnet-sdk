
# OCPI Command Response

## Structure

`OCPICommandResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int?` | Optional | OCPI status code, any value other than 1000 indicates an error. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

OCPICommandResponse oCPICommandResponse = new OCPICommandResponse
{
    StatusCode = 2001,
};
```

