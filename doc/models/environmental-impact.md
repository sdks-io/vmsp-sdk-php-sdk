
# Environmental Impact

Amount of waste produced/emitted per kWh.

## Structure

`EnvironmentalImpact`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `category` | [`string(EnvironmentalImpactCategoryEnum)`](../../doc/models/environmental-impact-category-enum.md) | Required | Categories of environmental impact values. | getCategory(): string | setCategory(string category): void |
| `amount` | `float` | Required | Amount of this portion in g/kWh. | getAmount(): float | setAmount(float amount): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EnvironmentalImpactBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\EnvironmentalImpactCategoryEnum;

$environmentalImpact = EnvironmentalImpactBuilder::init(
    EnvironmentalImpactCategoryEnum::NUCLEAR_WASTE,
    4.6
)->build();
```

