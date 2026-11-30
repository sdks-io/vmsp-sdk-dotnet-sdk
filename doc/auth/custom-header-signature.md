
# Custom Header Signature



Documentation for accessing and setting credentials for ocpiAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `string` | A fixed token header. Format `Token <token_value>`. | `Authorization` | `Authorization` |



**Note:** Auth credentials can be set using `OcpiAuthorizationCredentials` in the client builder and accessed through `OcpiAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```csharp
using EMobilityVMSPOCPIAPIs.Standard;
using EMobilityVMSPOCPIAPIs.Standard.Authentication;

namespace ConsoleApp;

EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
    .OcpiAuthorizationCredentials(
        new OcpiAuthorizationModel.Builder(
            "Authorization"
        )
        .Build())
    .Build();
```


