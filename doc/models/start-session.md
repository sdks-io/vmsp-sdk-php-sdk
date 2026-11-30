
# Start Session

The eMSP provides a Token that has to be used by the Charge Point.

## Structure

`StartSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `responseUrl` | `string` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StartSession requests. | getResponseUrl(): string | setResponseUrl(string responseUrl): void |
| `token` | [`StartSessionToken`](../../doc/models/start-session-token.md) | Required | The Token object describes the token information of an eMSP. CPOs can use this to build<br>a cache of known Tokens. When a request to authorize comes from a Charge Point, the CPO<br>can check against this cache to know to which eMSP they can later send a CDR. | getToken(): StartSessionToken | setToken(StartSessionToken token): void |
| `locationId` | `string` | Required | Location.id of the Location (belonging to the CPO this request is sent to) on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `64` | getLocationId(): string | setLocationId(string locationId): void |
| `evseUid` | `string` | Required | EVSE.uid of the EVSE of this Location on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `36` | getEvseUid(): string | setEvseUid(string evseUid): void |
| `connectorId` | `?string` | Optional | Optional Connector.id of the Connector of the EVSE on which a session is to be started. This field is required when the capability START_SESSION_CONNECTOR_REQUIRED is set on the EVSE.<br><br>**Constraints**: *Maximum Length*: `36` | getConnectorId(): ?string | setConnectorId(?string connectorId): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\StartSessionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\StartSessionTokenBuilder;

$startSession = StartSessionBuilder::init(
    'response_url2',
    StartSessionTokenBuilder::init(
        'contract_id4'
    )->build(),
    'location_id6',
    'evse_uid6'
)
    ->connectorId('connector_id8')
    ->build();
```

