
# OCPI Error Response Exception

## Structure

`OCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `object` | Optional | Optional additional error information.<br>Content is not strictly defined by OCPI and may be null. |
| `StatusCode` | `int?` | Optional | OCPI status code.<br>Any value other than 1000 indicates an error. |
| `StatusMessage` | `string` | Optional | Human-readable description of the error. |
| `Timestamp` | `DateTime?` | Optional | Timestamp when the error occurred. |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is OCPIErrorResponseException)
    {
        // TODO: Handle OCPIErrorResponseException
        Console.WriteLine(e.Message);
    }
}
```

