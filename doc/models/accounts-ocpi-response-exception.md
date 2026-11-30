
# Accounts OCPI Response Exception

OCPI Response envelope wrapping all successful responses.

## Structure

`AccountsOCPIResponseException`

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
    if (e is AccountsOCPIResponseException)
    {
        // TODO: Handle AccountsOCPIResponseException
        Console.WriteLine(e.Message);
    }
}
```

