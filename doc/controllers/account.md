# Account

```csharp
AccountController accountController = client.AccountController;
```

## Class Name

`AccountController`


# Get Account

Returns the account details for the authenticated user, including products, benefits, and eMAIDs.

```csharp
GetAccountAsync(
    string xRequestID,
    string xCorrelationID,
    string xCustomerID)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `xCustomerID` | `string` | Header, Required | Unique customer ID. |

## Response Type

**200**: OK

[`Task<Models.AccountResponse>`](../../doc/models/account-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
string xCustomerID = "X-Customer-ID0";
try
{
    AccountResponse result = await accountController.GetAccountAsync(
        xRequestID,
        xCorrelationID,
        xCustomerID
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AccountsOCPIErrorResponseException)
    {
       // TODO: Handle AccountsOCPIErrorResponseException exception here
    }
    if (e is AccountsOCPIUnauthorizedResponseException)
    {
       // TODO: Handle AccountsOCPIUnauthorizedResponseException exception here
    }
    if (e is AccountsOCPIResponseException)
    {
       // TODO: Handle AccountsOCPIResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseException`](../../doc/models/accounts-ocpi-error-response-exception.md) |
| 401 | Authorization failed. | [`AccountsOCPIUnauthorizedResponseException`](../../doc/models/accounts-ocpi-unauthorized-response-exception.md) |
| 404 | The requested resource was not found. | [`AccountsOCPIResponseException`](../../doc/models/accounts-ocpi-response-exception.md) |
| 500 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseException`](../../doc/models/accounts-ocpi-error-response-exception.md) |

