
# V3 Tariffs Response

## Structure

`V3TariffsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. |
| `StatusMessage` | `string` | Optional | An optional status message which may help when debugging. |
| `Timestamp` | `DateTime` | Required | The time this message was generated. |
| `Data` | [`List<Tariff>`](../../doc/models/tariff.md) | Optional | Response data object or list of objects. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

V3TariffsResponse v3TariffsResponse = new V3TariffsResponse
{
    StatusCode = 1000,
    Timestamp = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    StatusMessage = "status_message8",
    Data = new List<Tariff>
    {
        new Tariff
        {
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            Currency = "currency0",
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
            Type = TariffTypeEnum.ADHOCPAYMENT,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url6",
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
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            Currency = "currency0",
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
            Type = TariffTypeEnum.ADHOCPAYMENT,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url6",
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
            CountryCode = "country_code0",
            PartyId = "party_id2",
            Id = "id0",
            Currency = "currency0",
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
            Type = TariffTypeEnum.ADHOCPAYMENT,
            TariffAltText = new List<DisplayText>
            {
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
                new DisplayText
                {
                    Language = "language6",
                    Text = "text4",
                },
            },
            TariffAltUrl = "tariff_alt_url6",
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

