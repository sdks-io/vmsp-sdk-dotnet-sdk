# CD Rs PUSH

```csharp
CDRsPUSHController cDRsPUSHController = client.CDRsPUSHController;
```

## Class Name

`CDRsPUSHController`


# Receiver Post Cdr

Creates a new CDR. The POST method should contain the full and final CDR object.
CDRs cannot be changed or replaced once sent. Instead, a Credit CDR can be sent. Even though CDRs cannot change, it is possible that CDRs are delivered more than once.

```csharp
ReceiverPostCdrAsync(
    string xRequestID,
    string xCorrelationID,
    Models.CDR body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`CDR`](../../doc/models/cdr.md) | Body, Required | The new CDR object. |

## Response Type

**201**: CDR successfully created. The Location header contains the URL to the newly created CDR.

[`Task<Models.OCPIResponse>`](../../doc/models/ocpi-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
CDR body = new CDR
{
    CountryCode = "country_code6",
    PartyId = "party_id8",
    Id = "id6",
    StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    CdrToken = new CdrToken
    {
        CountryCode = "country_code8",
        PartyId = "party_id4",
        Type = TokenTypeEnum.OTHER,
        ContractId = "contract_id0",
    },
    AuthMethod = AuthMethodEnum.WHITELIST,
    CdrLocation = new CdrLocation
    {
        Id = "id4",
        Address = "address0",
        City = "city4",
        Country = "country8",
        Coordinates = new GeoLocation
        {
            Latitude = "50.770774",
            Longitude = "-126.104965",
        },
        EvseUid = "evse_uid2",
        EvseId = "evse_id6",
        ConnectorId = "connector_id0",
        ConnectorStandard = ConnectorTypeEnum.DOMESTICE,
        ConnectorFormat = ConnectorFormatEnum.SOCKET,
        ConnectorPowerType = PowerTypeEnum.AC1PHASE,
    },
    Currency = "currency6",
    ChargingPeriods = new List<ChargingPeriod>
    {
        new ChargingPeriod
        {
            StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Dimensions = new List<CdrDimension>
            {
                new CdrDimension
                {
                    Type = CdrDimensionTypeEnum.MAXPOWER,
                    Volume = 148.9,
                },
            },
        },
    },
    TotalCost = new Price
    {
        BeforeTaxes = 40.94,
    },
    TotalEnergy = 208.56,
    TotalTime = 184.48,
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};

try
{
    OCPIResponse result = await cDRsPUSHController.ReceiverPostCdrAsync(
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

