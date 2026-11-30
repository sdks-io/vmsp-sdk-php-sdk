
# Charging Period

A Charging Period consists of a start timestamp and a list of possible values that influence
this period, for example: amount of energy charged this period, maximum current during this
period etc.

## Structure

`ChargingPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDateTime` | `DateTime` | Required | Start timestamp of the charging period. A period ends when the next period starts. The last period ends when the session ends. | getStartDateTime(): \DateTime | setStartDateTime(\DateTime startDateTime): void |
| `dimensions` | [`CdrDimension[]`](../../doc/models/cdr-dimension.md) | Required | List of relevant values for this charging period.<br><br>**Constraints**: *Minimum Items*: `1` | getDimensions(): array | setDimensions(array dimensions): void |
| `tariffId` | `?string` | Optional | Unique identifier of the Tariff that is relevant for this Charging Period. If not provided, no Tariff is relevant during this period.<br><br>**Constraints**: *Maximum Length*: `64` | getTariffId(): ?string | setTariffId(?string tariffId): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ChargingPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrDimensionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;

$chargingPeriod = ChargingPeriodBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    [
        CdrDimensionBuilder::init(
            CdrDimensionTypeEnum::MAX_POWER,
            148.9
        )->build()
    ]
)
    ->tariffId('tariff_id0')
    ->build();
```

