
# OCPI Response Error Exception

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponseErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | `object` | Optional | Response data object or list of objects. |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is OCPIResponseErrorException)
    {
        // TODO: Handle OCPIResponseErrorException
        Console.WriteLine(e.Message);
    }
}
```

