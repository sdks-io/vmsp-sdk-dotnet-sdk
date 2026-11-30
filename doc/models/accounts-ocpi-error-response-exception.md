
# Accounts OCPI Error Response Exception

## Structure

`AccountsOCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `object` | Optional | - |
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
    if (e is AccountsOCPIErrorResponseException)
    {
        // TODO: Handle AccountsOCPIErrorResponseException
        Console.WriteLine(e.Message);
    }
}
```

