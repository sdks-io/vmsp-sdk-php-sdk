
# Energy Mix

This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff.

## Structure

`EnergyMix`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isGreenEnergy` | `bool` | Required | True if 100% from regenerative sources. (CO2 and nuclear waste is zero) | getIsGreenEnergy(): bool | setIsGreenEnergy(bool isGreenEnergy): void |
| `energySources` | [`?(EnergySource[])`](../../doc/models/energy-source.md) | Optional | Key-value pairs (enum + percentage) of energy sources of this location's tariff. | getEnergySources(): ?array | setEnergySources(?array energySources): void |
| `environImpact` | [`?(EnvironmentalImpact[])`](../../doc/models/environmental-impact.md) | Optional | Key-value pairs (enum + percentage) of nuclear waste and CO2 exhaust of this location's tariff. | getEnvironImpact(): ?array | setEnvironImpact(?array environImpact): void |
| `supplierName` | `?string` | Optional | Name of the energy supplier, delivering the energy for this location or tariff.<br><br>**Constraints**: *Maximum Length*: `64` | getSupplierName(): ?string | setSupplierName(?string supplierName): void |
| `energyProductName` | `?string` | Optional | Name of the energy supplier's product/tariff plan used at this location.<br><br>**Constraints**: *Maximum Length*: `64` | getEnergyProductName(): ?string | setEnergyProductName(?string energyProductName): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EnergyMixBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EnergySourceBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\EnergySourceCategoryEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EnvironmentalImpactBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\EnvironmentalImpactCategoryEnum;

$energyMix = EnergyMixBuilder::init(
    false
)
    ->energySources(
        [
            EnergySourceBuilder::init(
                EnergySourceCategoryEnum::COAL,
                123.6
            )->build(),
            EnergySourceBuilder::init(
                EnergySourceCategoryEnum::COAL,
                123.6
            )->build()
        ]
    )
    ->environImpact(
        [
            EnvironmentalImpactBuilder::init(
                EnvironmentalImpactCategoryEnum::NUCLEAR_WASTE,
                199.06
            )->build(),
            EnvironmentalImpactBuilder::init(
                EnvironmentalImpactCategoryEnum::NUCLEAR_WASTE,
                199.06
            )->build()
        ]
    )
    ->supplierName('supplier_name4')
    ->energyProductName('energy_product_name8')
    ->build();
```

