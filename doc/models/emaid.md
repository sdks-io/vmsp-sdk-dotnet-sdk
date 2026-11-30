
# Emaid

## Structure

`Emaid`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emaid` | `string` | Required | The eMAID string |
| `Vin` | `string` | Optional | Vehicle Identification Number |
| `Pcid` | `string` | Optional | Payment Contract ID |
| `PkiContractStartDate` | `DateTime?` | Optional | PKI contract start date |
| `PkiContractEndDate` | `DateTime?` | Optional | PKI contract end date |
| `TypeOfEmaid` | [`TypeOfEmaidEnum`](../../doc/models/type-of-emaid-enum.md) | Required | The type of eMAID. |
| `Status` | [`Status2Enum`](../../doc/models/status-2-enum.md) | Required | - |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Globalization;

Emaid emaid = new Emaid
{
    EmaidProp = "EMAID-0012345678",
    TypeOfEmaid = TypeOfEmaidEnum.PLUGANDCHARGE,
    Status = Status2Enum.DEACTIVATED,
    Vin = "1HGCM82633A123456",
    Pcid = "PCID-A1B2C3D4E5",
    PkiContractStartDate = DateTime.ParseExact("2026-01-01T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    PkiContractEndDate = DateTime.ParseExact("2026-12-31T00:00:00Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};
```

