
# Business Details

Business details of an operator, suboperator, or owner.

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Name of the operator.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Website` | `string` | Optional | Link to the operator's website. |
| `Logo` | [`Image`](../../doc/models/image.md) | Optional | This class references an image related to an EVSE in terms of a file name or url.<br>Per charge point an unlimited number of images of each type is allowed.<br>Recommended are at least two images where one is a network or provider logo and the second is a station photo. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

BusinessDetails businessDetails = new BusinessDetails
{
    Name = "name8",
    Website = "website4",
    Logo = new Image
    {
        Url = "url8",
        Category = ImageCategoryEnum.OTHER,
        Type = "type6",
        Thumbnail = "thumbnail0",
        Width = 88,
        Height = 60,
    },
};
```

