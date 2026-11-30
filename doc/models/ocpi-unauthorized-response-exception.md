
# OCPI Unauthorized Response Exception

## Structure

`OCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int?` | Optional | OCPI status code. |
| `StatusMessage` | `string` | Optional | Human-readable error description. |
| `Timestamp` | `DateTime?` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is OCPIUnauthorizedResponseException)
    {
        // TODO: Handle OCPIUnauthorizedResponseException
        Console.WriteLine(e.Message);
    }
}
```

