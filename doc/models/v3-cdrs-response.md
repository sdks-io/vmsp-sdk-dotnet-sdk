
# V3 Cdrs Response

## Structure

`V3CdrsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`List<CDR>`](../../doc/models/cdr.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

V3CdrsResponse v3CdrsResponse = new V3CdrsResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message0",
    Data = new List<CDR>
    {
        new CDR
        {
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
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
                    Latitude = "latitude4",
                    Longitude = "longitude4",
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
            Currency = "currency0",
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
            TotalEnergy = 172.9,
            TotalTime = 148.82,
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            SessionId = "session_id2",
            BookingId = "booking_id4",
            AuthorizationReference = "authorization_reference0",
            MeterId = "meter_id2",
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
        },
    },
};
```

