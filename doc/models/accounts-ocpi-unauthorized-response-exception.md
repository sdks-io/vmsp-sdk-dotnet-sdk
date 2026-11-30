
# Accounts OCPI Unauthorized Response Exception

## Structure

`AccountsOCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int?` | Optional | - |
| `StatusMessage` | `string` | Optional | - |
| `Timestamp` | `DateTime?` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is AccountsOCPIUnauthorizedResponseException)
    {
        // TODO: Handle AccountsOCPIUnauthorizedResponseException
        Console.WriteLine(e.Message);
    }
}
```

