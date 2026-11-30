# Locations PULL

```csharp
LocationsPULLController locationsPULLController = client.LocationsPULLController;
```

## Class Name

`LocationsPULLController`

## Methods

* [Sender Get Locations](../../doc/controllers/locations-pull.md#sender-get-locations)
* [Sender Get Location](../../doc/controllers/locations-pull.md#sender-get-location)


# Sender Get Locations

Fetch a list of Locations (paginated) and optionally filter on last_updated using date_from/date_to.

If the optional parameters date_from and/or date_to are provided, only Locations with
last_updated between the given date_from (including) and date_to (excluding) will be returned.

In order for this to work properly, the following logic MUST be implemented accordingly:
If an EVSE is updated, also the 'parent' Location's last_updated field needs to be updated.
Similarly, if a Connector is updated, the EVSE's last_updated and the Location's last_updated
fields need to be updated.

```csharp
SenderGetLocationsAsync(
    string xRequestID,
    string xCorrelationID,
    DateTime? dateFrom = null,
    DateTime? dateTo = null,
    int? limit = null,
    int? offset = 0)
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `dateFrom` | `DateTime?` | Query, Optional | Only return objects that have last_updated after or equal to this Date/Time (inclusive). |
| `dateTo` | `DateTime?` | Query, Optional | Only return objects that have last_updated up to this Date/Time, but not including (exclusive). |
| `limit` | `int?` | Query, Optional | Maximum number of objects to GET.<br><br>**Constraints**: `>= 1` |
| `offset` | `int?` | Query, Optional | The offset of the first object returned. Default is 0.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |

## Response Type

**200**: Successful response containing a list of Location objects.

[`Task<Models.V3LocationsResponse>`](../../doc/models/v3-locations-response.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
int? offset = 0;
try
{
    V3LocationsResponse result = await locationsPULLController.SenderGetLocationsAsync(
        xRequestID,
        xCorrelationID,
        null,
        null,
        null,
        offset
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


# Sender Get Location

Fetch a specific Location by its ID.

```csharp
SenderGetLocationAsync(
    string xRequestID,
    string xCorrelationID,
    string locationId,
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
| `locationId` | `string` | Template, Required | Location.id of the Location object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `64` |
| `oCPIToCountryCode` | `string` | Header, Optional | 'country code' of the CPO this message is to be sent to. This must match the `country_code` field of the entity. When it is not provided, the country code is "US".<br><br>**Default**: `"US"`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `string` | Header, Optional | 'party id' of the CPO this message is to be sent to. This must match the `party_id` field of the entity.<br>When no party ID is provided and the entity_id starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |

## Response Type

**200**: Successful response containing a specific Location object.

[`Task<Models.V3LocationsResponse1>`](../../doc/models/v3-locations-response-1.md)

## Example Usage

```csharp
string xRequestID = "X-Request-ID2";
string xCorrelationID = "X-Correlation-ID2";
string locationId = "location_id4";
string oCPIToCountryCode = "US";
string oCPIToPartyId = "GRL";
try
{
    V3LocationsResponse1 result = await locationsPULLController.SenderGetLocationAsync(
        xRequestID,
        xCorrelationID,
        locationId,
        oCPIToCountryCode,
        oCPIToPartyId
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
    if (e is OCPIResponseErrorException)
    {
       // TODO: Handle OCPIResponseErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |
| 404 | The requested resource was not found. | [`OCPIResponseErrorException`](../../doc/models/ocpi-response-error-exception.md) |

