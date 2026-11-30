
# Stop Session

Object to stop an ongoing session.

## Structure

`StopSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `responseUrl` | `string` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StopSession requests. | getResponseUrl(): string | setResponseUrl(string responseUrl): void |
| `sessionId` | `string` | Required | Session.id of the Session that is requested to be stopped.<br><br>**Constraints**: *Maximum Length*: `36` | getSessionId(): string | setSessionId(string sessionId): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\StopSessionBuilder;

$stopSession = StopSessionBuilder::init(
    'response_url4',
    'session_id4'
)->build();
```

