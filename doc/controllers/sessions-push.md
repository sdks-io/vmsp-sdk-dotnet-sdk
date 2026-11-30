# Sessions PUSH

```csharp
SessionsPUSHController sessionsPUSHController = client.SessionsPUSHController;
```

## Class Name

`SessionsPUSHController`


# Receiver Put Session

Inform the eMSP's system about a new/updated Session object in the CPO's system.

When a PUT request is received for an existing Session object (the object is PUT to the
same URL), the newly received Session object SHALL replace the existing object.

Any charging_periods from the existing object SHALL be replaced by the charging_periods
from the newly received Session object. If the new Session object does not contain
charging_periods (field is omitted or contains an empty list), the charging_periods of
the existing object SHALL be removed (replaced by the new empty list).

```csharp
ReceiverPutSessionAsync(
    string xRequestID,
    string xCorrelationID,
    string countryCode,
    string partyId,
    string sessionId,
    Models.Session body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `countryCode` | `string` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `sessionId` | `string` | Template, Required | Session.id of the Session object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `36` |
| `body` | [`Session`](../../doc/models/session.md) | Body, Required | New or updated Session object. |

## Response Type

**200**: Successful OCPI response.

[`Task<Models.OCPIResponse>`](../../doc/models/ocpi-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
string countryCode = "country_code0";
string partyId = "party_id2";
string sessionId = "session_id8";
Session body = new Session
{
    CountryCode = "country_code6",
    PartyId = "party_id8",
    Id = "id6",
    StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Kwh = 137.82,
    CdrToken = new CdrToken
    {
        CountryCode = "country_code8",
        PartyId = "party_id4",
        Type = TokenTypeEnum.OTHER,
        ContractId = "contract_id0",
    },
    AuthMethod = AuthMethodEnum.WHITELIST,
    LocationId = "location_id0",
    EvseUid = "evse_uid0",
    Currency = "currency6",
    Status = SessionStatusEnum.RESERVATION,
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};

try
{
    OCPIResponse result = await sessionsPUSHController.ReceiverPutSessionAsync(
        xRequestID,
        xCorrelationID,
        countryCode,
        partyId,
        sessionId,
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

