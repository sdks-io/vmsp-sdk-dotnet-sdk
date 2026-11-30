
# Additional Geo Location

This class defines an additional geo location that is relevant for the Charge Point. The geodetic system to be used is WGS 84.

## Structure

`AdditionalGeoLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `string` | Required | Latitude of the point in decimal degree. Example 50.770774. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `-?[0-9]{1,2}\.[0-9]{5,7}` |
| `Longitude` | `string` | Required | Longitude of the point in decimal degree. Example -126.104965. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `11`, *Pattern*: `-?[0-9]{1,3}\.[0-9]{5,7}` |
| `Name` | [`DisplayText`](../../doc/models/display-text.md) | Optional | Multi-language text with a language code and text value. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

AdditionalGeoLocation additionalGeoLocation = new AdditionalGeoLocation
{
    Latitude = "latitude6",
    Longitude = "longitude6",
    Name = new DisplayText
    {
        Language = "language2",
        Text = "text0",
    },
};
```

