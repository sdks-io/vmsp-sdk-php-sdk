
# Exceptional Period

Specifies one exceptional period for opening or access hours.

## Structure

`ExceptionalPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `periodBegin` | `DateTime` | Required | Begin of the exception. In UTC, time_zone field of the Location can be used to convert to local time. | getPeriodBegin(): \DateTime | setPeriodBegin(\DateTime periodBegin): void |
| `periodEnd` | `DateTime` | Required | End of the exception. In UTC, time_zone field of the Location can be used to convert to local time. | getPeriodEnd(): \DateTime | setPeriodEnd(\DateTime periodEnd): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ExceptionalPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;

$exceptionalPeriod = ExceptionalPeriodBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();
```

