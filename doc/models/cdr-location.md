
# Cdr Location

The CdrLocation class contains only the relevant information from the Location object
that is needed in a CDR.

## Structure

`CdrLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | Uniquely identifies the location within the CPO's platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` | getId(): string | setId(string id): void |
| `name` | `?string` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` | getName(): ?string | setName(?string name): void |
| `address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` | getAddress(): string | setAddress(string address): void |
| `city` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` | getCity(): string | setCity(string city): void |
| `postalCode` | `?string` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `state` | `?string` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` | getState(): ?string | setState(?string state): void |
| `country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getCountry(): string | setCountry(string country): void |
| `coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. | getCoordinates(): GeoLocation | setCoordinates(GeoLocation coordinates): void |
| `evseUid` | `string` | Required | Uniquely identifies the EVSE within the CPO's platform (and suboperator platforms).<br>Allowed to be set to '#NA' when this CDR is created for a reservation that never<br>resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` | getEvseUid(): string | setEvseUid(string evseUid): void |
| `evseId` | `string` | Required | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose<br>of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/). Allowed to be<br>set to '#NA' when this CDR is created for a reservation that never resulted in a charging<br>session.<br><br>**Constraints**: *Maximum Length*: `48` | getEvseId(): string | setEvseId(string evseId): void |
| `connectorId` | `string` | Required | Identifier of the connector within the EVSE. Allowed to be set to '#NA' when this CDR<br>is created for a reservation that never resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` | getConnectorId(): string | setConnectorId(string connectorId): void |
| `connectorStandard` | [`string(ConnectorTypeEnum)`](../../doc/models/connector-type-enum.md) | Required | The socket or plug standard of the charging point. | getConnectorStandard(): string | setConnectorStandard(string connectorStandard): void |
| `connectorFormat` | [`string(ConnectorFormatEnum)`](../../doc/models/connector-format-enum.md) | Required | The format of the connector, whether it is a socket or a plug. | getConnectorFormat(): string | setConnectorFormat(string connectorFormat): void |
| `connectorPowerType` | [`string(PowerTypeEnum)`](../../doc/models/power-type-enum.md) | Required | The type of power at the connector. | getConnectorPowerType(): string | setConnectorPowerType(string connectorPowerType): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorFormatEnum;
use EMobilityVMSPOCPIAPIsLib\Models\PowerTypeEnum;

$cdrLocation = CdrLocationBuilder::init(
    'id4',
    'address0',
    'city6',
    'country8',
    GeoLocationBuilder::init(
        '50.770774',
        '-126.104965'
    )->build(),
    'evse_uid2',
    'evse_id6',
    'connector_id0',
    ConnectorTypeEnum::DOMESTIC_K,
    ConnectorFormatEnum::SOCKET,
    PowerTypeEnum::AC_1_PHASE
)
    ->name('name4')
    ->postalCode('postal_code6')
    ->state('state0')
    ->build();
```

