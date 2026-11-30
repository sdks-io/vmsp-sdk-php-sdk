
# V3 Cdrs Response

## Structure

`V3CdrsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?(CDR[])`](../../doc/models/cdr.md) | Optional | Response data object or list of objects. | getData(): ?array | setData(?array data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\V3CdrsResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CDRBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrTokenBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TokenTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AuthMethodEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorFormatEnum;
use EMobilityVMSPOCPIAPIsLib\Models\PowerTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ChargingPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrDimensionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TaxAmountBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TaxIncludedEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffElementBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceComponentBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceLimitBuilder;

$v3CdrsResponse = V3CdrsResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message0')
    ->data(
        [
            CDRBuilder::init(
                'country_code0',
                'party_id2',
                'id0',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                CdrTokenBuilder::init(
                    'country_code8',
                    'party_id4',
                    TokenTypeEnum::OTHER,
                    'contract_id0'
                )->build(),
                AuthMethodEnum::WHITELIST,
                CdrLocationBuilder::init(
                    'id4',
                    'address0',
                    'city4',
                    'country8',
                    GeoLocationBuilder::init(
                        'latitude4',
                        'longitude4'
                    )->build(),
                    'evse_uid2',
                    'evse_id6',
                    'connector_id0',
                    ConnectorTypeEnum::DOMESTIC_E,
                    ConnectorFormatEnum::SOCKET,
                    PowerTypeEnum::AC_1_PHASE
                )
                    ->name('name4')
                    ->postalCode('postal_code6')
                    ->state('state0')
                    ->build(),
                'currency0',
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
                ],
                PriceBuilder::init(
                    40.94
                )
                    ->taxes(
                        [
                            TaxAmountBuilder::init(
                                'name0',
                                37.12
                            )
                                ->accountNumber('account_number0')
                                ->percentage(98.08)
                                ->build()
                        ]
                    )
                    ->build(),
                172.9,
                148.82,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->sessionId('session_id2')
                ->bookingId('booking_id4')
                ->authorizationReference('authorization_reference0')
                ->meterId('meter_id2')
                ->tariffs(
                    [
                        TariffBuilder::init(
                            'country_code8',
                            'party_id0',
                            'id8',
                            'currency8',
                            TaxIncludedEnum::NO,
                            [
                                TariffElementBuilder::init(
                                    [
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build()
                                    ]
                                )
                                    ->restrictions(
                                        TariffRestrictionsBuilder::init()
                                            ->startTime('start_time2')
                                            ->endTime('end_time6')
                                            ->startDate('start_date2')
                                            ->endDate('end_date4')
                                            ->minKwh(49.54)
                                            ->build()
                                    )
                                    ->build()
                            ],
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->type(TariffTypeEnum::PROFILE_FAST)
                            ->tariffAltText(
                                [
                                    DisplayTextBuilder::init(
                                        'language6',
                                        'text4'
                                    )->build()
                                ]
                            )
                            ->tariffAltUrl('tariff_alt_url4')
                            ->minPrice(
                                PriceLimitBuilder::init(
                                    101.04
                                )
                                    ->afterTaxes(247.66)
                                    ->build()
                            )
                            ->maxPrice(
                                PriceLimitBuilder::init(
                                    63.46
                                )
                                    ->afterTaxes(210.08)
                                    ->build()
                            )
                            ->build(),
                        TariffBuilder::init(
                            'country_code8',
                            'party_id0',
                            'id8',
                            'currency8',
                            TaxIncludedEnum::NO,
                            [
                                TariffElementBuilder::init(
                                    [
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build()
                                    ]
                                )
                                    ->restrictions(
                                        TariffRestrictionsBuilder::init()
                                            ->startTime('start_time2')
                                            ->endTime('end_time6')
                                            ->startDate('start_date2')
                                            ->endDate('end_date4')
                                            ->minKwh(49.54)
                                            ->build()
                                    )
                                    ->build()
                            ],
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->type(TariffTypeEnum::PROFILE_FAST)
                            ->tariffAltText(
                                [
                                    DisplayTextBuilder::init(
                                        'language6',
                                        'text4'
                                    )->build()
                                ]
                            )
                            ->tariffAltUrl('tariff_alt_url4')
                            ->minPrice(
                                PriceLimitBuilder::init(
                                    101.04
                                )
                                    ->afterTaxes(247.66)
                                    ->build()
                            )
                            ->maxPrice(
                                PriceLimitBuilder::init(
                                    63.46
                                )
                                    ->afterTaxes(210.08)
                                    ->build()
                            )
                            ->build(),
                        TariffBuilder::init(
                            'country_code8',
                            'party_id0',
                            'id8',
                            'currency8',
                            TaxIncludedEnum::NO,
                            [
                                TariffElementBuilder::init(
                                    [
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build(),
                                        PriceComponentBuilder::init(
                                            TariffDimensionTypeEnum::CONGESTION_TIME,
                                            107.9,
                                            52
                                        )
                                            ->vat(186.46)
                                            ->build()
                                    ]
                                )
                                    ->restrictions(
                                        TariffRestrictionsBuilder::init()
                                            ->startTime('start_time2')
                                            ->endTime('end_time6')
                                            ->startDate('start_date2')
                                            ->endDate('end_date4')
                                            ->minKwh(49.54)
                                            ->build()
                                    )
                                    ->build()
                            ],
                            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
                        )
                            ->type(TariffTypeEnum::PROFILE_FAST)
                            ->tariffAltText(
                                [
                                    DisplayTextBuilder::init(
                                        'language6',
                                        'text4'
                                    )->build()
                                ]
                            )
                            ->tariffAltUrl('tariff_alt_url4')
                            ->minPrice(
                                PriceLimitBuilder::init(
                                    101.04
                                )
                                    ->afterTaxes(247.66)
                                    ->build()
                            )
                            ->maxPrice(
                                PriceLimitBuilder::init(
                                    63.46
                                )
                                    ->afterTaxes(210.08)
                                    ->build()
                            )
                            ->build()
                    ]
                )
                ->build()
        ]
    )
    ->build();
```

