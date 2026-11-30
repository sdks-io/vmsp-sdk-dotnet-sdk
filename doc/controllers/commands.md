# Commands

```csharp
CommandsController commandsController = client.CommandsController;
```

## Class Name

`CommandsController`

## Methods

* [Receiver Post Start Session](../../doc/controllers/commands.md#receiver-post-start-session)
* [Receiver Post Stop Session](../../doc/controllers/commands.md#receiver-post-stop-session)


# Receiver Post Start Session

Request the Charge Point to start a transaction on the given EVSE/Connector.

```csharp
ReceiverPostStartSessionAsync(
    string xRequestID,
    string xCorrelationID,
    Models.StartSession body,
    string oCPIToCountryCode = "US",
    string oCPIToPartyId = null)
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`StartSession`](../../doc/models/start-session.md) | Body, Required | - |
| `oCPIToCountryCode` | `string` | Header, Optional | 'country code' of the CPO this message is to be sent to. This must match the `country_code` field of the entity. When it is not provided, the country code is "US".<br><br>**Default**: `"US"`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `string` | Header, Optional | 'party id' of the CPO this message is to be sent to. This must match the `party_id` field of the entity.<br>When no party ID is provided and the entity_id starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |

## Response Type

**200**: Request accepted by the CPO.

[`Task<Models.V3CommandsSTARTSESSIONResponse>`](../../doc/models/v3-commands-startsession-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
StartSession body = new StartSession
{
    ResponseUrl = "response_url6",
    Token = new StartSessionToken
    {
        ContractId = "contract_id4",
    },
    LocationId = "location_id0",
    EvseUid = "evse_uid0",
};

string oCPIToCountryCode = "US";
string oCPIToPartyId = "GRL";
try
{
    V3CommandsSTARTSESSIONResponse result = await commandsController.ReceiverPostStartSessionAsync(
        xRequestID,
        xCorrelationID,
        body,
        oCPIToCountryCode,
        oCPIToPartyId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is V3CommandsSTARTSESSION400ErrorException)
    {
       // TODO: Handle V3CommandsSTARTSESSION400ErrorException exception here
    }
    if (e is OCPIUnauthorizedResponseException)
    {
       // TODO: Handle OCPIUnauthorizedResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request not accepted. | [`V3CommandsSTARTSESSION400ErrorException`](../../doc/models/v3-commands-startsession-400-error-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |


# Receiver Post Stop Session

Request the Charge Point to stop an ongoing session.

```csharp
ReceiverPostStopSessionAsync(
    string xRequestID,
    string xCorrelationID,
    Models.StopSession body)
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`StopSession`](../../doc/models/stop-session.md) | Body, Required | - |

## Response Type

**200**: Request accepted by the CPO.

[`Task<Models.V3CommandsSTOPSESSIONResponse>`](../../doc/models/v3-commands-stopsession-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
StopSession body = new StopSession
{
    ResponseUrl = "response_url6",
    SessionId = "session_id2",
};

try
{
    V3CommandsSTOPSESSIONResponse result = await commandsController.ReceiverPostStopSessionAsync(
        xRequestID,
        xCorrelationID,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is OCPIErrorResponseException)
    {
       // TODO: Handle OCPIErrorResponseException exception here
    }
    if (e is OCPIUnauthorizedResponseException)
    {
       // TODO: Handle OCPIUnauthorizedResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

