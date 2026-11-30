
# Location

The Location object describes the location and its properties where a group of EVSEs
that belong together are installed. Typically, the Location object is the exact location
of the group of EVSEs, but it can also be the entrance of a parking garage which contains
these EVSEs. The exact way to reach each EVSE can be further specified by its own properties.

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChargingAccessibility` | `string` | Optional | Site accessibility by vehicle or program. This field is specific for Tesla chargers. |
| `CountryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Location.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `PartyId` | `string` | Required | ID of the CPO that 'owns' this Location (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Id` | `string` | Required | Uniquely identifies the location within the CPOs platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` |
| `Publish` | `bool` | Required | Defines if a Location may be published on a website or app etc.<br>When the same location has EVSEs that may be published and may not be published,<br>two 'Locations' should be created. |
| `Name` | `string` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` |
| `City` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` |
| `PostalCode` | `string` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `State` | `string` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Province` | `string` | Optional | Province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `RelatedLocations` | [`List<AdditionalGeoLocation>`](../../doc/models/additional-geo-location.md) | Optional | Geographical location of related points relevant to the user. |
| `ParkingType` | [`ParkingTypeEnum?`](../../doc/models/parking-type-enum.md) | Optional | Reflects the general type of the charge point's location. May be used for user information. |
| `Evses` | [`List<EVSE>`](../../doc/models/evse.md) | Optional | List of EVSEs that belong to this Location. |
| `HelpPhone` | `string` | Optional | Phone number for help or support at the location. New in OCPI 2.3.0.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Directions` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable directions on how to reach the location. |
| `Operator` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `Suboperator` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `Owner` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `Facilities` | [`List<FacilityEnum>`](../../doc/models/facility-enum.md) | Optional | Optional list of facilities this charging location directly belongs to. |
| `TimeZone` | `string` | Required | One of IANA tzdata's TZ-values representing the time zone of the location. Examples "Europe/Oslo", "Europe/Zurich".<br><br>**Constraints**: *Maximum Length*: `255` |
| `OpeningTimes` | [`Hours`](../../doc/models/hours.md) | Optional | Opening and access hours of the location. |
| `ChargingWhenClosed` | `bool?` | Optional | Indicates if the EVSEs are still charging outside the opening hours of the location. Default is true. |
| `Images` | [`List<Image>`](../../doc/models/image.md) | Optional | Links to images related to the location such as photos or logos. |
| `LastUpdated` | `DateTime` | Required | Timestamp when this Location or one of its EVSEs or Connectors were last updated (or created). |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Globalization;

Location location = new Location
{
    CountryCode = "country_code4",
    PartyId = "party_id6",
    Id = "id4",
    Publish = false,
    Address = "address0",
    City = "city6",
    Country = "country8",
    Coordinates = new GeoLocation
    {
        Latitude = "50.770774",
        Longitude = "-126.104965",
    },
    TimeZone = "time_zone6",
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ChargingAccessibility = "charging_accessibility4",
    Name = "name4",
    PostalCode = "postal_code6",
    State = "state0",
    Province = "province2",
};
```

