
# EVSE

The EVSE object describes the part that controls the power supply to a single EV in a single session.
It always belongs to a Location object. The object only contains directions to get from the location
itself to the EVSE (i.e. floor, physical_reference or directions).
An EVSE object has a list of Connectors which can not be used simultaneously: only one connector
per EVSE can be used at the time.

## Structure

`EVSE`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Uid` | `string` | Required | Uniquely identifies the EVSE within the CPOs platform (and suboperator platforms).<br>This field can never be changed, modified or renamed. This is the 'technical' identification<br>of the EVSE, not to be used as 'human readable' identification, use the field evse_id for that.<br><br>**Constraints**: *Maximum Length*: `36` |
| `EvseId` | `string` | Optional | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br>Optional because: if an evse_id is to be re-used in the real world, the evse_id can be removed<br>from an EVSE object if the status is set to REMOVED.<br><br>**Constraints**: *Maximum Length*: `48` |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |
| `StatusSchedule` | [`List<StatusSchedule>`](../../doc/models/status-schedule.md) | Optional | Indicates a planned status update of the EVSE. |
| `Capabilities` | [`List<CapabilityEnum>`](../../doc/models/capability-enum.md) | Optional | List of functionalities that the EVSE is capable of. |
| `Connectors` | [`List<Connector>`](../../doc/models/connector.md) | Required | List of available connectors on the EVSE.<br><br>**Constraints**: *Minimum Items*: `1` |
| `FloorLevel` | `string` | Optional | Level on which the Charge Point is located (in garage buildings) in the locally displayed numbering scheme.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Optional | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `PhysicalReference` | `string` | Optional | A number/string printed on the outside of the EVSE for visual identification.<br><br>**Constraints**: *Maximum Length*: `100` |
| `Directions` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Multi-language human-readable directions when more detailed information on how to reach the EVSE from the Location is required. |
| `ParkingRestrictions` | [`List<ParkingRestrictionEnum>`](../../doc/models/parking-restriction-enum.md) | Optional | All applicable restrictions on who can charge at the EVSE, apart from those related to the vehicle type. |
| `Images` | [`List<Image>`](../../doc/models/image.md) | Optional | Links to images related to the EVSE such as photos or logos. |
| `LastUpdated` | `DateTime` | Required | Timestamp when this EVSE or one of its Connectors was last updated (or created). |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

EVSE eVSE = new EVSE
{
    Uid = "uid2",
    Status = StatusEnum.REMOVED,
    Connectors = new List<Connector>
    {
        new Connector
        {
            Id = "id8",
            Standard = ConnectorTypeEnum.DOMESTICC,
            Format = ConnectorFormatEnum.SOCKET,
            PowerType = PowerTypeEnum.AC2PHASE,
            MaxVoltage = 152,
            MaxAmperage = 18,
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            MaxElectricPower = 34,
            TariffIds = new List<string>
            {
                "tariff_ids7",
                "tariff_ids8",
                "tariff_ids9",
            },
            TariffId = "tariff_id2",
            TermsAndConditions = "terms_and_conditions2",
        },
    },
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EvseId = "evse_id4",
    StatusSchedule = new List<StatusSchedule>
    {
        new StatusSchedule
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Status = StatusEnum.RESERVED,
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
        new StatusSchedule
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Status = StatusEnum.RESERVED,
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
        new StatusSchedule
        {
            PeriodBegin = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Status = StatusEnum.RESERVED,
            PeriodEnd = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
        },
    },
    Capabilities = new List<CapabilityEnum>
    {
        CapabilityEnum.DEBITCARDPAYABLE,
        CapabilityEnum.CREDITCARDPAYABLE,
    },
    FloorLevel = "floor_level6",
    Coordinates = new GeoLocation
    {
        Latitude = "latitude4",
        Longitude = "longitude4",
    },
};
```

