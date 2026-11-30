
# Regular Hours

Regular recurring operation or access hours.

## Structure

`RegularHours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `weekday` | `int` | Required | Number of day in the week, from Monday (1) till Sunday (7).<br><br>**Constraints**: `>= 1`, `<= 7` | getWeekday(): int | setWeekday(int weekday): void |
| `periodBegin` | `string` | Required | Begin of the regular period, in local time, given in hours and minutes. Must be in 24h format with leading zeros. Example "18:15".<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | getPeriodBegin(): string | setPeriodBegin(string periodBegin): void |
| `periodEnd` | `string` | Required | End of the regular period, in local time, syntax as for period_begin. Must be later than period_begin.<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | getPeriodEnd(): string | setPeriodEnd(string periodEnd): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\RegularHoursBuilder;

$regularHours = RegularHoursBuilder::init(
    7,
    'period_begin6',
    'period_end6'
)->build();
```

