
# V3 Commands STARTSESSION 400 Error Exception

## Structure

`V3CommandsSTARTSESSION400ErrorException`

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
    if (e is V3CommandsSTARTSESSION400ErrorException)
    {
        // TODO: Handle V3CommandsSTARTSESSION400ErrorException
        Console.WriteLine(e.Message);
    }
}
```

