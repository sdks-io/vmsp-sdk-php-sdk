
# Tariff Restrictions

A TariffRestrictions object describes if and when a Tariff Element becomes active or
inactive during a Charging Session. These restrictions are not to be interpreted as making
the Tariff Element applicable or not applicable for the entire Charging Session. When more
than one restriction is set, they are to be treated as a logical AND.

## Structure

`TariffRestrictions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startTime` | `?string` | Optional | Start time of day in local time, the time zone is defined in the time_zone field of<br>the Location, for example 13:30, valid from this time of the day. Must be in 24h<br>format with leading zeros. Hour/Minute separator ":".<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | getStartTime(): ?string | setStartTime(?string startTime): void |
| `endTime` | `?string` | Optional | End time of day in local time, the time zone is defined in the time_zone field of<br>the Location, for example 19:45, valid until this time of the day. Same syntax as<br>start_time. If end_time < start_time then the period wraps around to the next day.<br>To stop at end of the day use 00:00.<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | getEndTime(): ?string | setEndTime(?string endTime): void |
| `startDate` | `?string` | Optional | Start date in local time, the time zone is defined in the time_zone field of the<br>Location, for example 2015-12-24, valid from this day (inclusive). Format YYYY-MM-DD.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2}$` | getStartDate(): ?string | setStartDate(?string startDate): void |
| `endDate` | `?string` | Optional | End date in local time, the time zone is defined in the time_zone field of the<br>Location, for example 2015-12-27, valid until this day (exclusive). Format YYYY-MM-DD.<br><br>**Constraints**: *Pattern*: `^\d{4}-\d{2}-\d{2}$` | getEndDate(): ?string | setEndDate(?string endDate): void |
| `minKwh` | `?float` | Optional | Minimum consumed energy in kWh, for example 20, valid from this amount of energy (inclusive) being used. | getMinKwh(): ?float | setMinKwh(?float minKwh): void |
| `maxKwh` | `?float` | Optional | Maximum consumed energy in kWh, for example 50, valid until this amount of energy (exclusive) being used. | getMaxKwh(): ?float | setMaxKwh(?float maxKwh): void |
| `minCurrent` | `?float` | Optional | Sum of the minimum current (in Amperes) over all phases, for example 5. When the EV<br>is charging with more than, or equal to, the defined amount of current, this<br>TariffElement is/becomes active. If the charging current is or becomes lower, this<br>TariffElement is not or no longer valid and becomes inactive. | getMinCurrent(): ?float | setMinCurrent(?float minCurrent): void |
| `maxCurrent` | `?float` | Optional | Sum of the maximum current (in Amperes) over all phases, for example 20. When the EV<br>is charging with less than the defined amount of current, this TariffElement<br>becomes/is active. If the charging current is or becomes higher, this TariffElement<br>is not or no longer valid and becomes inactive. | getMaxCurrent(): ?float | setMaxCurrent(?float maxCurrent): void |
| `minPower` | `?float` | Optional | Minimum power in kW, for example 5. When the EV is charging with more than, or equal<br>to, the defined amount of power, this TariffElement is/becomes active. If the charging<br>power is or becomes lower, this TariffElement is not or no longer valid and becomes<br>inactive. | getMinPower(): ?float | setMinPower(?float minPower): void |
| `maxPower` | `?float` | Optional | Maximum power in kW, for example 20. When the EV is charging with less than the<br>defined amount of power, this TariffElement becomes/is active. If the charging power<br>is or becomes higher, this TariffElement is not or no longer valid and becomes<br>inactive. | getMaxPower(): ?float | setMaxPower(?float maxPower): void |
| `minDuration` | `?int` | Optional | Minimum duration in seconds the Charging Session MUST last (inclusive). When the<br>duration of a Charging Session is longer than the defined value, this TariffElement<br>is or becomes active. Before that moment, this TariffElement is not yet active. | getMinDuration(): ?int | setMinDuration(?int minDuration): void |
| `maxDuration` | `?int` | Optional | Maximum duration in seconds the Charging Session MUST last (exclusive). When the<br>duration of a Charging Session is shorter than the defined value, this TariffElement<br>is or becomes active. After that moment, this TariffElement is no longer active. | getMaxDuration(): ?int | setMaxDuration(?int maxDuration): void |
| `dayOfWeek` | [`?(string(DayOfWeekEnum)[])`](../../doc/models/day-of-week-enum.md) | Optional | Which day(s) of the week this TariffElement is active. | getDayOfWeek(): ?array | setDayOfWeek(?array dayOfWeek): void |
| `reservation` | [`?string(ReservationRestrictionTypeEnum)`](../../doc/models/reservation-restriction-type-enum.md) | Optional | Defines if a TariffElement is applicable for a reservation. | getReservation(): ?string | setReservation(?string reservation): void |
| `booking` | [`?string(BookingRestrictionTypeEnum)`](../../doc/models/booking-restriction-type-enum.md) | Optional | Defines if a TariffElement is applicable for booking costs. | getBooking(): ?string | setBooking(?string booking): void |
| `minVehicleSoc` | `?int` | Optional | Minimum vehicle state of charge in percentage. This TariffElement becomes active when the vehicle state of charge is greater than or equal to this value. This field is specific for Tesla chargers. | getMinVehicleSoc(): ?int | setMinVehicleSoc(?int minVehicleSoc): void |
| `minCongestionThreshold` | `?int` | Optional | Minimum site congestion threshold in percentage. This TariffElement becomes active when the site's congestion level is greater than or equal to this value. This field is specific for Tesla chargers. | getMinCongestionThreshold(): ?int | setMinCongestionThreshold(?int minCongestionThreshold): void |
| `maxCongestion` | `?int` | Optional | Tesla specific: for charging idle fees | getMaxCongestion(): ?int | setMaxCongestion(?int maxCongestion): void |
| `minCongestion` | `?int` | Optional | Tesla specific: for charging idle fees | getMinCongestion(): ?int | setMinCongestion(?int minCongestion): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;

$tariffRestrictions = TariffRestrictionsBuilder::init()
    ->startTime('start_time8')
    ->endTime('end_time6')
    ->startDate('start_date8')
    ->endDate('end_date4')
    ->minKwh(225.44)
    ->build();
```

