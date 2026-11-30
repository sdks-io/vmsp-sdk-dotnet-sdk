
# CDR 1

Response data object or list of objects.

## Structure

`CDR1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CountryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this CDR.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `PartyId` | `string` | Required | ID of the CPO that 'owns' this CDR (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Id` | `string` | Required | Uniquely identifies the CDR.<br><br>**Constraints**: *Maximum Length*: `64` |
| `StartDateTime` | `DateTime` | Required | Start timestamp of the charging session, or in-case of a reservation (before the start of a session) the start of the reservation. |
| `EndDateTime` | `DateTime` | Required | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `SessionId` | `string` | Optional | Unique ID of the Session for which this CDR is sent. Is only allowed to be omitted when the CPO has not implemented the Sessions module or this CDR is the result of a reservation that never became a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `BookingId` | `string` | Optional | Unique ID of the Booking for which this CDR can also be sent. Is only allowed to be omitted when the Session was reserved.<br><br>**Constraints**: *Maximum Length*: `36` |
| `CdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `AuthMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `AuthorizationReference` | `string` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `CdrLocation` | [`CdrLocation`](../../doc/models/cdr-location.md) | Required | The CdrLocation class contains only the relevant information from the Location object<br>that is needed in a CDR. |
| `MeterId` | `string` | Optional | Identification of the Meter inside the Charge Point.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Currency` | `string` | Required | Currency of the CDR in ISO 4217 Code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Tariffs` | [`List<Tariff>`](../../doc/models/tariff.md) | Optional | List of relevant Tariffs, see the Tariffs module. When relevant, a "Free of Charge"<br>tariff should also be in this list, and point to a defined "Free of Charge" Tariff. |
| `ChargingPeriods` | [`List<ChargingPeriod>`](../../doc/models/charging-period.md) | Required | List of Charging Periods that make up this charging session.<br><br>**Constraints**: *Minimum Items*: `1` |
| `SignedData` | [`SignedData`](../../doc/models/signed-data.md) | Optional | This class contains all the information of the signed data. Which encoding method is used,<br>if needed, the public key and a list of signed values. |
| `TotalCost` | [`Price`](../../doc/models/price.md) | Required | Price information with tax details. |
| `TotalFixedCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `TotalEnergy` | `double` | Required | Total energy charged, in kWh. |
| `TotalEnergyCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `TotalTime` | `double` | Required | Total duration of the charging session (including the duration of charging and not charging), in hours. |
| `TotalTimeCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `TotalParkingTime` | `double?` | Optional | Total duration of the charging session where the EV was not charging (no energy was transferred between EVSE and EV), in hours. |
| `TotalParkingCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `TotalReservationCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `Remark` | `string` | Optional | Optional remark, can be used to provide additional human readable information to the CDR, for example reason why a transaction was stopped.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - |
| `InvoiceReferenceId` | `string` | Optional | This field can be used to reference an invoice, that will later be sent for this CDR. Making it easier to link a CDR to a given invoice. Maybe even group CDRs that will be on the same invoice.<br><br>**Constraints**: *Maximum Length*: `39` |
| `Credit` | `bool?` | Optional | When set to true, this is a Credit CDR, and the field credit_reference_id needs to be set as well. |
| `CreditReferenceId` | `string` | Optional | Is required to be set for a Credit CDR. This SHALL contain the id of the CDR for which this is a Credit CDR.<br><br>**Constraints**: *Maximum Length*: `39` |
| `HomeChargingCompensation` | `bool?` | Optional | When set to true, this CDR is for a charging session using the home charger of the EV Driver for which the energy cost needs to be financially compensated to the EV Driver. |
| `LastUpdated` | `DateTime` | Required | Timestamp when this CDR was last updated (or created). |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

CDR1 cDR1 = new CDR1
{
    CountryCode = "country_code8",
    PartyId = "party_id0",
    Id = "id8",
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
        Name = "name4",
        PostalCode = "postal_code6",
        State = "state0",
    },
    Currency = "currency8",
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
            TariffId = "tariff_id2",
        },
    },
    TotalCost = new Price
    {
        BeforeTaxes = 40.94,
        Taxes = new List<TaxAmount>
        {
            new TaxAmount
            {
                Name = "name0",
                Amount = 37.12,
                AccountNumber = "account_number0",
                Percentage = 98.08,
            },
        },
    },
    TotalEnergy = 78.68,
    TotalTime = 54.6,
    LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    SessionId = "session_id0",
    BookingId = "booking_id2",
    AuthorizationReference = "authorization_reference8",
    MeterId = "meter_id0",
    Tariffs = new List<Tariff>
    {
        new Tariff
        {
            CountryCode = "country_code8",
            PartyId = "party_id0",
            Id = "id8",
            Currency = "currency8",
            TaxIncluded = TaxIncludedEnum.NO,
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
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                    },
                    Restrictions = new TariffRestrictions
                    {
                        StartTime = "start_time2",
                        EndTime = "end_time6",
                        StartDate = "start_date2",
                        EndDate = "end_date4",
                        MinKwh = 49.54,
                    },
                },
            },
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Type = TariffTypeEnum.PROFILEFAST,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url4",
            MinPrice = new PriceLimit
            {
                BeforeTaxes = 101.04,
                AfterTaxes = 247.66,
            },
            MaxPrice = new PriceLimit
            {
                BeforeTaxes = 63.46,
                AfterTaxes = 210.08,
            },
        },
        new Tariff
        {
            CountryCode = "country_code8",
            PartyId = "party_id0",
            Id = "id8",
            Currency = "currency8",
            TaxIncluded = TaxIncludedEnum.NO,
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
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                    },
                    Restrictions = new TariffRestrictions
                    {
                        StartTime = "start_time2",
                        EndTime = "end_time6",
                        StartDate = "start_date2",
                        EndDate = "end_date4",
                        MinKwh = 49.54,
                    },
                },
            },
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Type = TariffTypeEnum.PROFILEFAST,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url4",
            MinPrice = new PriceLimit
            {
                BeforeTaxes = 101.04,
                AfterTaxes = 247.66,
            },
            MaxPrice = new PriceLimit
            {
                BeforeTaxes = 63.46,
                AfterTaxes = 210.08,
            },
        },
        new Tariff
        {
            CountryCode = "country_code8",
            PartyId = "party_id0",
            Id = "id8",
            Currency = "currency8",
            TaxIncluded = TaxIncludedEnum.NO,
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
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                        new PriceComponent
                        {
                            Type = TariffDimensionTypeEnum.CONGESTIONTIME,
                            Price = 107.9,
                            StepSize = 52,
                            Vat = 186.46,
                        },
                    },
                    Restrictions = new TariffRestrictions
                    {
                        StartTime = "start_time2",
                        EndTime = "end_time6",
                        StartDate = "start_date2",
                        EndDate = "end_date4",
                        MinKwh = 49.54,
                    },
                },
            },
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Type = TariffTypeEnum.PROFILEFAST,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url4",
            MinPrice = new PriceLimit
            {
                BeforeTaxes = 101.04,
                AfterTaxes = 247.66,
            },
            MaxPrice = new PriceLimit
            {
                BeforeTaxes = 63.46,
                AfterTaxes = 210.08,
            },
        },
    },
};
```

