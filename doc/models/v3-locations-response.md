
# V3 Locations Response

## Structure

`V3LocationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`List<Location>`](../../doc/models/location.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

V3LocationsResponse v3LocationsResponse = new V3LocationsResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message2",
    Data = new List<Location>
    {
        new Location
        {
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            Publish = false,
            Address = "address6",
            City = "city0",
            Country = "country4",
            Coordinates = new GeoLocation
            {
                Latitude = "latitude4",
                Longitude = "longitude4",
            },
            TimeZone = "time_zone2",
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            ChargingAccessibility = "charging_accessibility0",
            Name = "name0",
            PostalCode = "postal_code2",
            State = "state6",
            Province = "province4",
        },
    },
};
```

