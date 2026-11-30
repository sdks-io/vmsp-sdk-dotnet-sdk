
# Tariff

A Tariff object consists of a list of one or more Tariff Elements, which in turn consist of
Price Components. A Tariff Element is a group of Price Components that apply under the same
conditions. The rules for the conditions under which a Tariff Element applies are known as
its "restrictions". A Price Component describes how the usage of a particular dimension
(time, energy, etcetera) is mapped to an amount of money owed.

When the list of Tariff Elements contains more than one Element that has a Price Component
for a certain dimension, then the first Tariff Element with a Price Component for that
dimension in the list with matching Tariff Restrictions will be used.

To define a "Free of Charge" tariff in OCPI, a Tariff containing one Tariff Element with
no restrictions containing one Price Component with type = FLAT and price = 0.00 has to
be provided.

## Structure

`Tariff`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CountryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Tariff.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `PartyId` | `string` | Required | ID of the CPO that 'owns' this Tariff (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Id` | `string` | Required | Uniquely identifies the tariff within the CPO's platform (and suboperator platforms).<br><br>**Constraints**: *Maximum Length*: `64` |
| `Currency` | `string` | Required | ISO-4217 code of the currency of this tariff.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `Type` | [`TariffTypeEnum?`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `TariffAltText` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | List of multi-language alternative tariff info texts. |
| `TariffAltUrl` | `string` | Optional | URL to a web page that contains an explanation of the tariff information in human readable form. |
| `MinPrice` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `MaxPrice` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `PreauthorizeAmount` | `double?` | Optional | The amount that a Payment Terminal Provider should preauthorize when handling card<br>payment for a Session with this Tariff. |
| `TaxIncluded` | [`TaxIncludedEnum`](../../doc/models/tax-included-enum.md) | Required | Indicates whether tax is included in the tariff price components. |
| `Elements` | [`List<TariffElement>`](../../doc/models/tariff-element.md) | Required | List of Tariff Elements.<br><br>**Constraints**: *Minimum Items*: `1` |
| `StartDateTime` | `DateTime?` | Optional | The time when this tariff becomes active, in UTC. time_zone field of the Location can<br>be used to convert to local time. Typically used for a new tariff that is already given<br>with the location, before it becomes active. |
| `EndDateTime` | `DateTime?` | Optional | The time after which this tariff is no longer valid, in UTC. time_zone field of the<br>Location can be used to convert to local time. Typically used when this tariff is going<br>to be replaced with a different tariff in the near future. |
| `EnergyMix` | [`EnergyMix`](../../doc/models/energy-mix.md) | Optional | This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff. |
| `LastUpdated` | `DateTime` | Required | Timestamp when this Tariff was last updated (or created). |
| `ShellServiceProductId` | `string` | Optional | Unique identifier for the service, which has a one-to-one relationship with the corresponding product identifier (shell_service_product_ID).<br><br>**Constraints**: *Maximum Length*: `100` |
| `ShellServiceProviderName` | `string` | Optional | Name of the service provider, which has a one-to-one relationship with the corresponding product name (shell_service_provider_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `ShellServiceName` | `string` | Optional | Name of the charging service, which has a one-to-one relationship with the corresponding product name (shell_service_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `LegacyType` | [`TariffTypeEnum?`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;
using System.Globalization;

Tariff tariff = new Tariff
{
    CountryCode = "country_code6",
    PartyId = "party_id8",
    Id = "id6",
    Currency = "currency6",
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
    Type = TariffTypeEnum.PROFILECHEAP,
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
    TariffAltUrl = "tariff_alt_url2",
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
    ShellServiceProductId = "ionna-premium",
    ShellServiceProviderName = "ChargingNetwork",
    ShellServiceName = "IONNA Premium",
};
```

