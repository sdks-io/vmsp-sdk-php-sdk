
# EVSE

The EVSE object describes the part that controls the power supply to a single EV in a single session.
It always belongs to a Location object. The object only contains directions to get from the location
itself to the EVSE (i.e. floor, physical_reference or directions).
An EVSE object has a list of Connectors which can not be used simultaneously: only one connector
per EVSE can be used at the time.

## Structure

`EVSE`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `uid` | `string` | Required | Uniquely identifies the EVSE within the CPOs platform (and suboperator platforms).<br>This field can never be changed, modified or renamed. This is the 'technical' identification<br>of the EVSE, not to be used as 'human readable' identification, use the field evse_id for that.<br><br>**Constraints**: *Maximum Length*: `36` | getUid(): string | setUid(string uid): void |
| `evseId` | `?string` | Optional | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br>Optional because: if an evse_id is to be re-used in the real world, the evse_id can be removed<br>from an EVSE object if the status is set to REMOVED.<br><br>**Constraints**: *Maximum Length*: `48` | getEvseId(): ?string | setEvseId(?string evseId): void |
| `status` | [`string(StatusEnum)`](../../doc/models/status-enum.md) | Required | The status of an EVSE. | getStatus(): string | setStatus(string status): void |
| `statusSchedule` | [`?(StatusSchedule[])`](../../doc/models/status-schedule.md) | Optional | Indicates a planned status update of the EVSE. | getStatusSchedule(): ?array | setStatusSchedule(?array statusSchedule): void |
| `capabilities` | [`?(string(CapabilityEnum)[])`](../../doc/models/capability-enum.md) | Optional | List of functionalities that the EVSE is capable of. | getCapabilities(): ?array | setCapabilities(?array capabilities): void |
| `connectors` | [`Connector[]`](../../doc/models/connector.md) | Required | List of available connectors on the EVSE.<br><br>**Constraints**: *Minimum Items*: `1` | getConnectors(): array | setConnectors(array connectors): void |
| `floorLevel` | `?string` | Optional | Level on which the Charge Point is located (in garage buildings) in the locally displayed numbering scheme.<br><br>**Constraints**: *Maximum Length*: `4` | getFloorLevel(): ?string | setFloorLevel(?string floorLevel): void |
| `coordinates` | [`?GeoLocation`](../../doc/models/geo-location.md) | Optional | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. | getCoordinates(): ?GeoLocation | setCoordinates(?GeoLocation coordinates): void |
| `physicalReference` | `?string` | Optional | A number/string printed on the outside of the EVSE for visual identification.<br><br>**Constraints**: *Maximum Length*: `100` | getPhysicalReference(): ?string | setPhysicalReference(?string physicalReference): void |
| `directions` | [`?(DisplayText[])`](../../doc/models/display-text.md) | Optional | Multi-language human-readable directions when more detailed information on how to reach the EVSE from the Location is required. | getDirections(): ?array | setDirections(?array directions): void |
| `parkingRestrictions` | [`?(string(ParkingRestrictionEnum)[])`](../../doc/models/parking-restriction-enum.md) | Optional | All applicable restrictions on who can charge at the EVSE, apart from those related to the vehicle type. | getParkingRestrictions(): ?array | setParkingRestrictions(?array parkingRestrictions): void |
| `images` | [`?(Image[])`](../../doc/models/image.md) | Optional | Links to images related to the EVSE such as photos or logos. | getImages(): ?array | setImages(?array images): void |
| `lastUpdated` | `DateTime` | Required | Timestamp when this EVSE or one of its Connectors was last updated (or created). | getLastUpdated(): \DateTime | setLastUpdated(\DateTime lastUpdated): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EVSEBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\StatusEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ConnectorBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorFormatEnum;
use EMobilityVMSPOCPIAPIsLib\Models\PowerTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\StatusScheduleBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CapabilityEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;

$eVSE = EVSEBuilder::init(
    'uid2',
    StatusEnum::REMOVED,
    [
        ConnectorBuilder::init(
            'id8',
            ConnectorTypeEnum::DOMESTIC_C,
            ConnectorFormatEnum::SOCKET,
            PowerTypeEnum::AC_2_PHASE,
            152,
            18,
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
        )
            ->maxElectricPower(34)
            ->tariffIds(
                [
                    'tariff_ids7',
                    'tariff_ids8',
                    'tariff_ids9'
                ]
            )
            ->tariffId('tariff_id2')
            ->termsAndConditions('terms_and_conditions2')
            ->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->evseId('evse_id4')
    ->statusSchedule(
        [
            StatusScheduleBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                StatusEnum::RESERVED
            )
                ->periodEnd(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->build(),
            StatusScheduleBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                StatusEnum::RESERVED
            )
                ->periodEnd(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->build(),
            StatusScheduleBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                StatusEnum::RESERVED
            )
                ->periodEnd(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->build()
        ]
    )
    ->capabilities(
        [
            CapabilityEnum::DEBIT_CARD_PAYABLE,
            CapabilityEnum::CREDIT_CARD_PAYABLE
        ]
    )
    ->floorLevel('floor_level6')
    ->coordinates(
        GeoLocationBuilder::init(
            'latitude4',
            'longitude4'
        )->build()
    )->build();
```

