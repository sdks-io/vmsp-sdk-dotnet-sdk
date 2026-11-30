
# OCPI Response

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | `object` | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using EMobilityVMSPOCPIAPIs.Standard.Utilities;
using System.Globalization;

OCPIResponse oCPIResponse = new OCPIResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message2",
    Data = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

