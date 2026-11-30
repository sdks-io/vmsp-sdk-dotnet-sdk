
# Image

This class references an image related to an EVSE in terms of a file name or url.
Per charge point an unlimited number of images of each type is allowed.
Recommended are at least two images where one is a network or provider logo and the second is a station photo.

## Structure

`Image`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Url` | `string` | Required | URL from where the image data can be fetched through a web browser. |
| `Thumbnail` | `string` | Optional | URL from where a thumbnail of the image can be fetched through a web browser. |
| `Category` | [`ImageCategoryEnum`](../../doc/models/image-category-enum.md) | Required | The category of an image to obtain the correct usage in a user presentation. The category has to be set accordingly to the image content in order to guarantee the right usage. |
| `Type` | `string` | Required | Image type like: gif, jpeg, png, svg.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Width` | `int?` | Optional | Width of the full scale image. |
| `Height` | `int?` | Optional | Height of the full scale image. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

Image image = new Image
{
    Url = "url0",
    Category = ImageCategoryEnum.OPERATOR,
    Type = "type6",
    Thumbnail = "thumbnail2",
    Width = 228,
    Height = 120,
};
```

