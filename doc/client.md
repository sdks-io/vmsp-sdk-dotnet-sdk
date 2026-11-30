
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Url | `Models.UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum.Enum_apitestshellcomnaev` |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| BearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| OcpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

## Code-Based Initialization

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

## Configuration-Based Initialization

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

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## eMobility VMSP OCPI APIsClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AccountController | Gets AccountController controller. |
| CDRsPULLController | Gets CDRsPULLController controller. |
| CDRsPUSHController | Gets CDRsPUSHController controller. |
| CommandsController | Gets CommandsController controller. |
| CommandsCallbackController | Gets CommandsCallbackController controller. |
| LocationsPULLController | Gets LocationsPULLController controller. |
| LocationsPUSHController | Gets LocationsPUSHController controller. |
| SessionsPULLController | Gets SessionsPULLController controller. |
| SessionsPUSHController | Gets SessionsPUSHController controller. |
| TariffsPULLController | Gets TariffsPULLController controller. |
| TariffsPUSHController | Gets TariffsPUSHController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| Url | This variable specifies the type of environment. Environments:   * `api.shell.com/na/ev` - Production   * `api-test.shell.com/na/ev` - TEST | `Models.UrlEnum` |
| BearerAuthorizationCredentials | Gets the credentials to use with BearerAuthorization. | [`IBearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) |
| OcpiAuthorizationCredentials | Gets the credentials to use with OcpiAuthorization. | [`IOcpiAuthorizationCredentials`](auth/custom-header-signature.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the eMobility VMSP OCPI APIsClient using the values provided for the builder. | `Builder` |

## eMobility VMSP OCPI APIsClient Builder Class

Class to build instances of eMobility VMSP OCPI APIsClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `Url(Models.UrlEnum url)` | This variable specifies the type of environment. Environments:   * `api.shell.com/na/ev` - Production   * `api-test.shell.com/na/ev` - TEST | `Builder` |
| `BearerAuthorizationCredentials(Action<BearerAuthorizationModel.Builder> action)` | Sets credentials for BearerAuthorization. | `Builder` |
| `OcpiAuthorizationCredentials(Action<OcpiAuthorizationModel.Builder> action)` | Sets credentials for OcpiAuthorization. | `Builder` |

