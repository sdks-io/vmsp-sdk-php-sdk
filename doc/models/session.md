
# Session

The Session object describes one charging session. That doesn't mean it is required that energy
has been transferred between EV and the Charge Point. It is possible that the EV never took
energy from the Charge Point because it was instructed not to take energy by the driver.
But as the EV was connected to the Charge Point, some form of start tariff, park tariff or
reservation cost might be relevant.

## Structure

`Session`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Session.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getCountryCode(): string | setCountryCode(string countryCode): void |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Session (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getPartyId(): string | setPartyId(string partyId): void |
| `id` | `string` | Required | The unique id that identifies the charging session in the CPO platform.<br><br>**Constraints**: *Maximum Length*: `36` | getId(): string | setId(string id): void |
| `startDateTime` | `DateTime` | Required | The timestamp when the session became ACTIVE in the Charge Point.<br>When the session is still PENDING, this field SHALL be set to the time the Session was<br>created at the Charge Point. When a Session goes from PENDING to ACTIVE, this field SHALL<br>be updated to the moment the Session went to ACTIVE in the Charge Point. | getStartDateTime(): \DateTime | setStartDateTime(\DateTime startDateTime): void |
| `endDateTime` | `?DateTime` | Optional | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. | getEndDateTime(): ?\DateTime | setEndDateTime(?\DateTime endDateTime): void |
| `kwh` | `float` | Required | How many kWh were charged. | getKwh(): float | setKwh(float kwh): void |
| `cdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. | getCdrToken(): CdrToken | setCdrToken(CdrToken cdrToken): void |
| `authMethod` | [`string(AuthMethodEnum)`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. | getAuthMethod(): string | setAuthMethod(string authMethod): void |
| `authorizationReference` | `?string` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` | getAuthorizationReference(): ?string | setAuthorizationReference(?string authorizationReference): void |
| `addOnFee` | [`?(AddOnFee[])`](../../doc/models/add-on-fee.md) | Optional | - | getAddOnFee(): ?array | setAddOnFee(?array addOnFee): void |
| `locationId` | `string` | Required | Location.id of the Location object of this CPO, on which the charging session is/was happening.<br><br>**Constraints**: *Maximum Length*: `64` | getLocationId(): string | setLocationId(string locationId): void |
| `evseUid` | `string` | Required | EVSE.uid of the EVSE of this Location on which the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no EVSE yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` | getEvseUid(): string | setEvseUid(string evseUid): void |
| `connectorId` | `?string` | Optional | Connector.id of the Connector of this Location where the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no connector yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` | getConnectorId(): ?string | setConnectorId(?string connectorId): void |
| `currency` | `string` | Required | ISO 4217 code of the currency used for this session.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getCurrency(): string | setCurrency(string currency): void |
| `chargingPeriods` | [`?(ChargingPeriod[])`](../../doc/models/charging-period.md) | Optional | An optional list of Charging Periods that can be used to calculate and verify the total cost. | getChargingPeriods(): ?array | setChargingPeriods(?array chargingPeriods): void |
| `totalCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalCost(): ?Price | setTotalCost(?Price totalCost): void |
| `status` | [`string(SessionStatusEnum)`](../../doc/models/session-status-enum.md) | Required | Defines the state of a session. | getStatus(): string | setStatus(string status): void |
| `lastUpdated` | `DateTime` | Required | Timestamp when this Session was last updated (or created). | getLastUpdated(): \DateTime | setLastUpdated(\DateTime lastUpdated): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\SessionBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrTokenBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TokenTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AuthMethodEnum;
use EMobilityVMSPOCPIAPIsLib\Models\SessionStatusEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AddOnFeeBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ChargeTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AddOnFeeTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ChargingPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrDimensionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;

$session = SessionBuilder::init(
    'country_code8',
    'party_id0',
    'id8',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    59.2,
    CdrTokenBuilder::init(
        'country_code8',
        'party_id4',
        TokenTypeEnum::OTHER,
        'contract_id0'
    )->build(),
    AuthMethodEnum::COMMAND,
    'location_id2',
    'evse_uid8',
    'currency8',
    SessionStatusEnum::IDLING,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->endDateTime(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->authorizationReference('authorization_reference8')
    ->addOnFee(
        [
            AddOnFeeBuilder::init()
                ->name(ChargeTypeEnum::TAX)
                ->description('description6')
                ->amount(251.98)
                ->feeCharged(35.08)
                ->type(AddOnFeeTypeEnum::HOURLY)
                ->build(),
            AddOnFeeBuilder::init()
                ->name(ChargeTypeEnum::TAX)
                ->description('description6')
                ->amount(251.98)
                ->feeCharged(35.08)
                ->type(AddOnFeeTypeEnum::HOURLY)
                ->build()
        ]
    )
    ->connectorId('connector_id4')
    ->chargingPeriods(
        [
            ChargingPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                [
                    CdrDimensionBuilder::init(
                        CdrDimensionTypeEnum::MAX_POWER,
                        148.9
                    )->build(),
                    CdrDimensionBuilder::init(
                        CdrDimensionTypeEnum::MAX_POWER,
                        148.9
                    )->build()
                ]
            )
                ->tariffId('tariff_id2')
                ->build(),
            ChargingPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                [
                    CdrDimensionBuilder::init(
                        CdrDimensionTypeEnum::MAX_POWER,
                        148.9
                    )->build(),
                    CdrDimensionBuilder::init(
                        CdrDimensionTypeEnum::MAX_POWER,
                        148.9
                    )->build()
                ]
            )
                ->tariffId('tariff_id2')
                ->build()
        ]
    )
    ->build();
```

