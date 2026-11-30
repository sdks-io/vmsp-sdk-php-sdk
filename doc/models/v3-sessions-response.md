
# V3 Sessions Response

## Structure

`V3SessionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?(Session[])`](../../doc/models/session.md) | Optional | Response data object or list of objects. | getData(): ?array | setData(?array data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\V3SessionsResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\SessionBuilder;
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

$v3SessionsResponse = V3SessionsResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message6')
    ->data(
        [
            SessionBuilder::init(
                'country_code0',
                'party_id2',
                'id0',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                82.52,
                CdrTokenBuilder::init(
                    'country_code8',
                    'party_id4',
                    TokenTypeEnum::OTHER,
                    'contract_id0'
                )->build(),
                AuthMethodEnum::WHITELIST,
                'location_id4',
                'evse_uid4',
                'currency0',
                SessionStatusEnum::IDLING,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->endDateTime(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->authorizationReference('authorization_reference0')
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
                ->connectorId('connector_id6')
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
                ->build(),
            SessionBuilder::init(
                'country_code0',
                'party_id2',
                'id0',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                82.52,
                CdrTokenBuilder::init(
                    'country_code8',
                    'party_id4',
                    TokenTypeEnum::OTHER,
                    'contract_id0'
                )->build(),
                AuthMethodEnum::WHITELIST,
                'location_id4',
                'evse_uid4',
                'currency0',
                SessionStatusEnum::IDLING,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->endDateTime(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->authorizationReference('authorization_reference0')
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
                ->connectorId('connector_id6')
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
                ->build()
        ]
    )
    ->build();
```

