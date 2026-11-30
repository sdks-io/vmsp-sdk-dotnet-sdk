
# Session

The Session object describes one charging session. That doesn't mean it is required that energy
has been transferred between EV and the Charge Point. It is possible that the EV never took
energy from the Charge Point because it was instructed not to take energy by the driver.
But as the EV was connected to the Charge Point, some form of start tariff, park tariff or
reservation cost might be relevant.

## Structure

`Session`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CountryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Session.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `PartyId` | `string` | Required | ID of the CPO that 'owns' this Session (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Id` | `string` | Required | The unique id that identifies the charging session in the CPO platform.<br><br>**Constraints**: *Maximum Length*: `36` |
| `StartDateTime` | `DateTime` | Required | The timestamp when the session became ACTIVE in the Charge Point.<br>When the session is still PENDING, this field SHALL be set to the time the Session was<br>created at the Charge Point. When a Session goes from PENDING to ACTIVE, this field SHALL<br>be updated to the moment the Session went to ACTIVE in the Charge Point. |
| `EndDateTime` | `DateTime?` | Optional | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `Kwh` | `double` | Required | How many kWh were charged. |
| `CdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `AuthMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `AuthorizationReference` | `string` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - |
| `LocationId` | `string` | Required | Location.id of the Location object of this CPO, on which the charging session is/was happening.<br><br>**Constraints**: *Maximum Length*: `64` |
| `EvseUid` | `string` | Required | EVSE.uid of the EVSE of this Location on which the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no EVSE yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `ConnectorId` | `string` | Optional | Connector.id of the Connector of this Location where the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no connector yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `Currency` | `string` | Required | ISO 4217 code of the currency used for this session.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `ChargingPeriods` | [`List<ChargingPeriod>`](../../doc/models/charging-period.md) | Optional | An optional list of Charging Periods that can be used to calculate and verify the total cost. |
| `TotalCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `Status` | [`SessionStatusEnum`](../../doc/models/session-status-enum.md) | Required | Defines the state of a session. |
| `LastUpdated` | `DateTime` | Required | Timestamp when this Session was last updated (or created). |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

Session session = new Session
{
    CountryCode = "country_code8",
    PartyId = "party_id0",
    Id = "id8",
    StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Kwh = 59.2,
    CdrToken = new CdrToken
    {
        CountryCode = "country_code8",
        PartyId = "party_id4",
        Type = TokenTypeEnum.OTHER,
        ContractId = "contract_id0",
    },
    AuthMethod = AuthMethodEnum.COMMAND,
    LocationId = "location_id2",
    EvseUid = "evse_uid8",
    Currency = "currency8",
    Status = SessionStatusEnum.IDLING,
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    AuthorizationReference = "authorization_reference8",
    AddOnFee = new List<AddOnFee>
    {
        new AddOnFee
        {
            Name = ChargeTypeEnum.TAX,
            Description = "description6",
            Amount = 251.98,
            FeeCharged = 35.08,
            Type = AddOnFeeTypeEnum.HOURLY,
        },
        new AddOnFee
        {
            Name = ChargeTypeEnum.TAX,
            Description = "description6",
            Amount = 251.98,
            FeeCharged = 35.08,
            Type = AddOnFeeTypeEnum.HOURLY,
        },
    },
    ConnectorId = "connector_id4",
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
                new CdrDimension
                {
                    Type = CdrDimensionTypeEnum.MAXPOWER,
                    Volume = 148.9,
                },
            },
            TariffId = "tariff_id2",
        },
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
                new CdrDimension
                {
                    Type = CdrDimensionTypeEnum.MAXPOWER,
                    Volume = 148.9,
                },
            },
            TariffId = "tariff_id2",
        },
    },
};
```

