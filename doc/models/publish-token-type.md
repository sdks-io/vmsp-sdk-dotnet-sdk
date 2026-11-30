
# Publish Token Type

Defines the set of values that identify a token to which a Location might be published.
At least one of the following fields SHALL be set: uid, visual_number, or group_id.
When uid is set, type SHALL also be set.
When visual_number is set, issuer SHALL also be set.

## Structure

`PublishTokenType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Uid` | `string` | Optional | Unique ID by which this Token can be identified.<br><br>**Constraints**: *Maximum Length*: `36` |
| `Type` | [`TokenTypeEnum?`](../../doc/models/token-type-enum.md) | Optional | The type of token. |
| `VisualNumber` | `string` | Optional | Visual readable number/identification as printed on the Token (RFID card).<br><br>**Constraints**: *Maximum Length*: `64` |
| `Issuer` | `string` | Optional | Issuing company, most of the times the name of the company printed on the token (RFID card), not necessarily the eMSP.<br><br>**Constraints**: *Maximum Length*: `64` |
| `GroupId` | `string` | Optional | This ID groups a couple of tokens. This can be used to make two or more tokens work as one.<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

PublishTokenType publishTokenType = new PublishTokenType
{
    Uid = "uid8",
    Type = TokenTypeEnum.EMAID,
    VisualNumber = "visual_number8",
    Issuer = "issuer8",
    GroupId = "group_id2",
};
```

