
# Stop Session

Object to stop an ongoing session.

## Structure

`StopSession`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseUrl` | `string` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StopSession requests. |
| `SessionId` | `string` | Required | Session.id of the Session that is requested to be stopped.<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```csharp
using EMobilityVMSPOCPIAPIs.Standard.Models;

StopSession stopSession = new StopSession
{
    ResponseUrl = "response_url4",
    SessionId = "session_id4",
};
```

