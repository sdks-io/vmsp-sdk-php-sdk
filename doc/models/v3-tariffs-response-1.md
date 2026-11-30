
# V3 Tariffs Response 1

## Structure

`V3TariffsResponse1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?Tariff1`](../../doc/models/tariff-1.md) | Optional | Response data object or list of objects. | getData(): ?Tariff1 | setData(?Tariff1 data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\V3TariffsResponse1Builder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\Tariff1Builder;
use EMobilityVMSPOCPIAPIsLib\Models\TaxIncludedEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffElementBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceComponentBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceLimitBuilder;

$v3TariffsResponse1 = V3TariffsResponse1Builder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message2')
    ->data(
        Tariff1Builder::init(
            'country_code0',
            'party_id2',
            'id0',
            'currency0',
            TaxIncludedEnum::YES,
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
                    ->build(),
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
                    ->build(),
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
            ->type(TariffTypeEnum::AD_HOC_PAYMENT)
            ->tariffAltText(
                [
                    DisplayTextBuilder::init(
                        'language6',
                        'text4'
                    )->build(),
                    DisplayTextBuilder::init(
                        'language6',
                        'text4'
                    )->build(),
                    DisplayTextBuilder::init(
                        'language6',
                        'text4'
                    )->build()
                ]
            )
            ->tariffAltUrl('tariff_alt_url6')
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
    )
    ->build();
```

