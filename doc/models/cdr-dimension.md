
# Cdr Dimension

A dimension value for a charging period.

## Structure

`CdrDimension`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`CdrDimensionTypeEnum`](../../doc/models/cdr-dimension-type-enum.md) | Required | Defines the type of a CDR dimension. Some of these values are not useful for CDRs,<br>and SHALL therefore only be used in Sessions (marked as Session Only). |
| `Volume` | `double` | Required | Volume of the dimension consumed, measured according to the dimension type. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

CdrDimension cdrDimension = new CdrDimension
{
    Type = CdrDimensionTypeEnum.ENERGY,
    Volume = 237.18,
};
```

