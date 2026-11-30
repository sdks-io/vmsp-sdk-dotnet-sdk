
# Signed Data

This class contains all the information of the signed data. Which encoding method is used,
if needed, the public key and a list of signed values.

## Structure

`SignedData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EncodingMethod` | `string` | Required | The name of the encoding used in the SignedData field. This is the name given to the encoding by a company or group of companies.<br><br>**Constraints**: *Maximum Length*: `36` |
| `EncodingMethodVersion` | `int?` | Optional | Version of the EncodingMethod (when applicable). |
| `PublicKey` | `string` | Optional | Public key used to sign the data, base64 encoded.<br><br>**Constraints**: *Maximum Length*: `512` |
| `SignedValues` | [`List<SignedValue>`](../../doc/models/signed-value.md) | Required | One or more signed values.<br><br>**Constraints**: *Minimum Items*: `1` |
| `Url` | `string` | Optional | URL that can be shown to an EV driver. This URL gives the EV driver the possibility to check the signed data from a charging session.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;
using System.Collections.Generic;

SignedData signedData = new SignedData
{
    EncodingMethod = "encoding_method6",
    SignedValues = new List<SignedValue>
    {
        new SignedValue
        {
            Nature = "nature2",
            PlainData = "plain_data4",
            SignedData = "signed_data0",
        },
    },
    EncodingMethodVersion = 236,
    PublicKey = "public_key4",
    Url = "url6",
};
```

