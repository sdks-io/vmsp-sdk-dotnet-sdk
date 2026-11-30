
# Add on Fee

## Structure

`AddOnFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | [`ChargeTypeEnum?`](../../doc/models/charge-type-enum.md) | Optional | - |
| `Description` | `string` | Optional | Description of the add-on fee |
| `Amount` | `double?` | Optional | Amount of the add-on fee |
| `FeeCharged` | `double?` | Optional | Fee charged |
| `Type` | [`AddOnFeeTypeEnum?`](../../doc/models/add-on-fee-type-enum.md) | Optional | - |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

AddOnFee addOnFee = new AddOnFee
{
    Name = ChargeTypeEnum.RFIDFEE,
    Description = "description6",
    Amount = 79.98,
    FeeCharged = 136.92,
    Type = AddOnFeeTypeEnum.HOURLY,
};
```

