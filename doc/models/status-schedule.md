
# Status Schedule

This type is used to schedule status periods in the future. The eMSP can provide this information to the EV user for trip planning purposes. A period MAY have no end.

## Structure

`StatusSchedule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `periodBegin` | `DateTime` | Required | Begin of the scheduled period. | getPeriodBegin(): \DateTime | setPeriodBegin(\DateTime periodBegin): void |
| `periodEnd` | `?DateTime` | Optional | End of the scheduled period, if known. | getPeriodEnd(): ?\DateTime | setPeriodEnd(?\DateTime periodEnd): void |
| `status` | [`string(StatusEnum)`](../../doc/models/status-enum.md) | Required | The status of an EVSE. | getStatus(): string | setStatus(string status): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\StatusScheduleBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\StatusEnum;

$statusSchedule = StatusScheduleBuilder::init(
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    StatusEnum::RESERVED
)
    ->periodEnd(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
    ->build();
```

