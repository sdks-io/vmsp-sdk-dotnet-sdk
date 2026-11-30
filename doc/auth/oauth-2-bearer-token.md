
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for bearerAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| AccessToken | `string` | The OAuth 2.0 Access Token to use for API requests. | `AccessToken` | `AccessToken` |



**Note:** Auth credentials can be set using `BearerAuthorizationCredentials` in the client builder and accessed through `BearerAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using EMobilityVMSPOCPIAPIs.Standard;
using EMobilityVMSPOCPIAPIs.Standard.Authentication;

namespace ConsoleApp;

EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
    .BearerAuthorizationCredentials(
        new BearerAuthorizationModel.Builder(
            "AccessToken"
        )
        .Build())
    .Build();
```


