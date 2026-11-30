
# Hours

Opening and access hours of the location.

## Structure

`Hours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `twentyfourseven` | `bool` | Required | True to represent 24 hours a day and 7 days a week, except the given exceptions. | getTwentyfourseven(): bool | setTwentyfourseven(bool twentyfourseven): void |
| `regularHours` | [`?(RegularHours[])`](../../doc/models/regular-hours.md) | Optional | Regular hours, weekday-based. Only to be used if twentyfourseven=false, then this field needs to contain at least one RegularHours object. | getRegularHours(): ?array | setRegularHours(?array regularHours): void |
| `exceptionalOpenings` | [`?(ExceptionalPeriod[])`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is operating/accessible. Additional to regular_hours. May overlap regular rules. | getExceptionalOpenings(): ?array | setExceptionalOpenings(?array exceptionalOpenings): void |
| `exceptionalClosings` | [`?(ExceptionalPeriod[])`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is not operating/accessible. Overwriting regular_hours and exceptional_openings. | getExceptionalClosings(): ?array | setExceptionalClosings(?array exceptionalClosings): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\HoursBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\RegularHoursBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ExceptionalPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;

$hours = HoursBuilder::init(
    false
)
    ->regularHours(
        [
            RegularHoursBuilder::init(
                7,
                'period_begin4',
                'period_end4'
            )->build(),
            RegularHoursBuilder::init(
                7,
                'period_begin4',
                'period_end4'
            )->build(),
            RegularHoursBuilder::init(
                7,
                'period_begin4',
                'period_end4'
            )->build()
        ]
    )
    ->exceptionalOpenings(
        [
            ExceptionalPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )->build()
        ]
    )
    ->exceptionalClosings(
        [
            ExceptionalPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )->build(),
            ExceptionalPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )->build(),
            ExceptionalPeriodBuilder::init(
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )->build()
        ]
    )->build();
```

