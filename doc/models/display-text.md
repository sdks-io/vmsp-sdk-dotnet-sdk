
# Display Text

Multi-language text with a language code and text value.

## Structure

`DisplayText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Language` | `string` | Required | Language Code ISO 639-1.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `Text` | `string` | Required | Text to be displayed to an end user. No markup, html etc. allowed.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

DisplayText displayText = new DisplayText
{
    Language = "language2",
    Text = "text0",
};
```

