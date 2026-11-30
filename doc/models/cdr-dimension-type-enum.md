
# Cdr Dimension Type Enum

Defines the type of a CDR dimension. Some of these values are not useful for CDRs,
and SHALL therefore only be used in Sessions (marked as Session Only).

## Enumeration

`CdrDimensionTypeEnum`

## Fields

| Name |
|  --- |
| `CURRENT` |
| `ENERGY` |
| `ENERGY_EXPORT` |
| `ENERGY_IMPORT` |
| `MAX_CURRENT` |
| `MIN_CURRENT` |
| `MAX_POWER` |
| `MIN_POWER` |
| `PARKING_TIME` |
| `POWER` |
| `RESERVATION_TIME` |
| `RESERVATION_EXPIRES` |
| `RESERVATION_OVERTIME` |
| `STATE_OF_CHARGE` |
| `TIME` |
| `MIN` |
| `MAX` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;

$cdrDimensionType = CdrDimensionTypeEnum::STATE_OF_CHARGE;
```

