
# Booking Restriction Type Enum

Defines if a TariffElement is applicable for booking costs.

## Enumeration

`BookingRestrictionTypeEnum`

## Fields

| Name |
|  --- |
| `BOOKING` |
| `BOOKING_EXPIRES` |
| `BOOKING_CANCELLATION_FEES` |
| `BOOKING_OVERTIME` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\BookingRestrictionTypeEnum;

$bookingRestrictionType = BookingRestrictionTypeEnum::BOOKING_CANCELLATION_FEES;
```

