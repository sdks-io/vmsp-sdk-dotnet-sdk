
# Tax Amount

Tax information for a price component.

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | A description of the tax. In countries where a tax name is required like Canada this can be something like "QST". In countries where this is not required, this can be something more generic like "VAT" or "General Sales Tax". |
| `AccountNumber` | `string` | Optional | Tax Account Number of the business entity remitting these taxes. Optional as this is not required in all countries. |
| `Percentage` | `double?` | Optional | Tax percentage. Optional as this is not required in all countries. |
| `Amount` | `double` | Required | The amount of money of this tax that is due. |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

TaxAmount taxAmount = new TaxAmount
{
    Name = "name8",
    Amount = 60.3,
    AccountNumber = "account_number8",
    Percentage = 121.26,
};
```

