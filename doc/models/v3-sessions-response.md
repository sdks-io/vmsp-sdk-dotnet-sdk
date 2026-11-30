
# V3 Sessions Response

## Structure

`V3SessionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`List<Session>`](../../doc/models/session.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

V3SessionsResponse v3SessionsResponse = new V3SessionsResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message6",
    Data = new List<Session>
    {
        new Session
        {
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Kwh = 82.52,
            CdrToken = new CdrToken
            {
                CountryCode = "country_code8",
                PartyId = "party_id4",
                Type = TokenTypeEnum.OTHER,
                ContractId = "contract_id0",
            },
            AuthMethod = AuthMethodEnum.WHITELIST,
            LocationId = "location_id4",
            EvseUid = "evse_uid4",
            Currency = "currency0",
            Status = SessionStatusEnum.IDLING,
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            EndDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            AuthorizationReference = "authorization_reference0",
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
                new AddOnFee
                {
                    Name = ChargeTypeEnum.TAX,
                    Description = "description6",
                    Amount = 251.98,
                    FeeCharged = 35.08,
                    Type = AddOnFeeTypeEnum.HOURLY,
                },
            },
            ConnectorId = "connector_id6",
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
        },
        new Session
        {
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            StartDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Kwh = 82.52,
            CdrToken = new CdrToken
            {
                CountryCode = "country_code8",
                PartyId = "party_id4",
                Type = TokenTypeEnum.OTHER,
                ContractId = "contract_id0",
            },
            AuthMethod = AuthMethodEnum.WHITELIST,
            LocationId = "location_id4",
            EvseUid = "evse_uid4",
            Currency = "currency0",
            Status = SessionStatusEnum.IDLING,
            LastUpdated = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            EndDateTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            AuthorizationReference = "authorization_reference0",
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
                new AddOnFee
                {
                    Name = ChargeTypeEnum.TAX,
                    Description = "description6",
                    Amount = 251.98,
                    FeeCharged = 35.08,
                    Type = AddOnFeeTypeEnum.HOURLY,
                },
            },
            ConnectorId = "connector_id6",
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
        },
    },
};
```

