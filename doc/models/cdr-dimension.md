
# Cdr Dimension

A dimension value for a charging period.

## Structure

`CdrDimension`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`string(CdrDimensionTypeEnum)`](../../doc/models/cdr-dimension-type-enum.md) | Required | Defines the type of a CDR dimension. Some of these values are not useful for CDRs,<br>and SHALL therefore only be used in Sessions (marked as Session Only). | getType(): string | setType(string type): void |
| `volume` | `float` | Required | Volume of the dimension consumed, measured according to the dimension type. | getVolume(): float | setVolume(float volume): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrDimensionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;

$cdrDimension = CdrDimensionBuilder::init(
    CdrDimensionTypeEnum::ENERGY,
    237.18
)->build();
```

