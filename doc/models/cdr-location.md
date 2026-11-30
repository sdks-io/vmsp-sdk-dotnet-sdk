
# Cdr Location

The CdrLocation class contains only the relevant information from the Location object
that is needed in a CDR.

## Structure

`CdrLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Uniquely identifies the location within the CPO's platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` |
| `Name` | `string` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` |
| `City` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` |
| `PostalCode` | `string` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `State` | `string` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `EvseUid` | `string` | Required | Uniquely identifies the EVSE within the CPO's platform (and suboperator platforms).<br>Allowed to be set to '#NA' when this CDR is created for a reservation that never<br>resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `EvseId` | `string` | Required | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose<br>of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/). Allowed to be<br>set to '#NA' when this CDR is created for a reservation that never resulted in a charging<br>session.<br><br>**Constraints**: *Maximum Length*: `48` |
| `ConnectorId` | `string` | Required | Identifier of the connector within the EVSE. Allowed to be set to '#NA' when this CDR<br>is created for a reservation that never resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `ConnectorStandard` | [`ConnectorTypeEnum`](../../doc/models/connector-type-enum.md) | Required | The socket or plug standard of the charging point. |
| `ConnectorFormat` | [`ConnectorFormatEnum`](../../doc/models/connector-format-enum.md) | Required | The format of the connector, whether it is a socket or a plug. |
| `ConnectorPowerType` | [`PowerTypeEnum`](../../doc/models/power-type-enum.md) | Required | The type of power at the connector. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

CdrLocation cdrLocation = new CdrLocation
{
    Id = "id4",
    Address = "address0",
    City = "city6",
    Country = "country8",
    Coordinates = new GeoLocation
    {
        Latitude = "50.770774",
        Longitude = "-126.104965",
    },
    EvseUid = "evse_uid2",
    EvseId = "evse_id6",
    ConnectorId = "connector_id0",
    ConnectorStandard = ConnectorTypeEnum.DOMESTICK,
    ConnectorFormat = ConnectorFormatEnum.SOCKET,
    ConnectorPowerType = PowerTypeEnum.AC1PHASE,
    Name = "name4",
    PostalCode = "postal_code6",
    State = "state0",
};
```

