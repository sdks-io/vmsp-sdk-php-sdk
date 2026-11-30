
# Energy Source

Key-value pairs (enum + percentage) of energy sources. All given values of all categories should add up to 100 percent.

## Structure

`EnergySource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `source` | [`string(EnergySourceCategoryEnum)`](../../doc/models/energy-source-category-enum.md) | Required | Categories of energy sources. | getSource(): string | setSource(string source): void |
| `percentage` | `float` | Required | Percentage of this source (0-100) in the mix. | getPercentage(): float | setPercentage(float percentage): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EnergySourceBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\EnergySourceCategoryEnum;

$energySource = EnergySourceBuilder::init(
    EnergySourceCategoryEnum::WIND,
    222.64
)->build();
```

