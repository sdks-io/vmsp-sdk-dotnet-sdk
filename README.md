
# Getting Started with eMobility VMSP OCPI APIs

## Introduction

eMobility VMSP OCPI APIs. This set of APIs are for North Americas Region. These set of APIs lets you manage

- Find & get list of all EV locations.
- Get updates on the status of the charger on updated locations.
- Manage CDRs (Charge Detail Records).
- Manage tariffs and pricing information.
- Manage accounts and their details.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package sdksio.VmspSDK --version 0.0.1
```

You can also view the package at:
https://www.nuget.org/packages/sdksio.VmspSDK/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Url | `Models.UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum.Enum_apitestshellcomnaev` |
| Environment | [`Environment`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| BearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| OcpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using EMobilityVMSPOCPIAPIs.Standard;
using EMobilityVMSPOCPIAPIs.Standard.Authentication;
using EMobilityVMSPOCPIAPIs.Standard.Models;

namespace ConsoleApp;

EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
    .BearerAuthorizationCredentials(
        new BearerAuthorizationModel.Builder(
            "AccessToken"
        )
        .Build())
    .OcpiAuthorizationCredentials(
        new OcpiAuthorizationModel.Builder(
            "Authorization"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(EMobilityVMSPOCPIAPIs.Standard.Environment.Production)
    .Url(UrlEnum.EnumApitestshellcomnaev)
    .Build();
```

### Configuration-Based Initialization

```csharp
using EMobilityVMSPOCPIAPIs.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = EMobilityVMSPOCPIAPIsClient
    .FromConfiguration(configuration.GetSection("EMobilityVMSPOCPIAPIs"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuthorization (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)
* [`ocpiAuthorization (Custom Header Signature)`](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)

## List of APIs

* [CD Rs PULL](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/cd-rs-pull.md)
* [CD Rs PUSH](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/cd-rs-push.md)
* [Commands Callback](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/commands-callback.md)
* [Locations PULL](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/locations-pull.md)
* [Locations PUSH](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/locations-push.md)
* [Sessions PULL](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/sessions-pull.md)
* [Sessions PUSH](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/sessions-push.md)
* [Tariffs PULL](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/tariffs-pull.md)
* [Tariffs PUSH](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/tariffs-push.md)
* [Account](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/account.md)
* [Commands](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/controllers/commands.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiHelper](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/vmsp-sdk-dotnet-sdk/tree/0.0.1/doc/unix-date-time-converter.md)

