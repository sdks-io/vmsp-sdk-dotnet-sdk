# Tariffs PUSH

```csharp
TariffsPUSHController tariffsPUSHController = client.TariffsPUSHController;
```

## Class Name

`TariffsPUSHController`


# Receiver Put Tariff

Push new or updated Tariff object to the eMSP.

```csharp
ReceiverPutTariffAsync(
    string xRequestID,
    string xCorrelationID,
    string countryCode,
    string partyId,
    string tariffId,
    Models.Tariff body)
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
| `tariffId` | `string` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Tariff`](../../doc/models/tariff.md) | Body, Required | New or updated Tariff object. |

## Response Type

**200**: Successful OCPI response.

[`Task<Models.OCPIResponse>`](../../doc/models/ocpi-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
string countryCode = "country_code0";
string partyId = "party_id2";
string tariffId = "tariff_id0";
Tariff body = new Tariff
{
    CountryCode = "country_code6",
    PartyId = "party_id8",
    Id = "id6",
    Currency = "currency6",
    TaxIncluded = TaxIncludedEnum.YES,
    Elements = new List<TariffElement>
    {
        new TariffElement
        {
            PriceComponents = new List<PriceComponent>
            {
                new PriceComponent
                {
                    Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                    Price = 107.9,
                    StepSize = 52,
                },
            },
        },
    },
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ShellServiceProductId = "ionna-premium",
    ShellServiceProviderName = "ChargingNetwork",
    ShellServiceName = "IONNA Premium",
};

try
{
    OCPIResponse result = await tariffsPUSHController.ReceiverPutTariffAsync(
        xRequestID,
        xCorrelationID,
        countryCode,
        partyId,
        tariffId,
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

