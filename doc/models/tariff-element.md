
# Tariff Element

A Tariff Element is a group of Price Components that share a set of restrictions under
which they apply. That the Price Components share the same restrictions does not mean that
at any time, they either all apply or all do not apply. Applicable Price Components are
looked up separately for each dimension.

## Structure

`TariffElement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `priceComponents` | [`PriceComponent[]`](../../doc/models/price-component.md) | Required | List of Price Components that each describe how a certain dimension is priced.<br><br>**Constraints**: *Minimum Items*: `1` | getPriceComponents(): array | setPriceComponents(array priceComponents): void |
| `restrictions` | [`?TariffRestrictions`](../../doc/models/tariff-restrictions.md) | Optional | A TariffRestrictions object describes if and when a Tariff Element becomes active or<br>inactive during a Charging Session. These restrictions are not to be interpreted as making<br>the Tariff Element applicable or not applicable for the entire Charging Session. When more<br>than one restriction is set, they are to be treated as a logical AND. | getRestrictions(): ?TariffRestrictions | setRestrictions(?TariffRestrictions restrictions): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffElementBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceComponentBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;

$tariffElement = TariffElementBuilder::init(
    [
        PriceComponentBuilder::init(
            TariffDimensionTypeEnum::CONGESTION_TIME,
            107.9,
            52
        )
            ->vat(186.46)
            ->build()
    ]
)
    ->restrictions(
        TariffRestrictionsBuilder::init()
            ->startTime('start_time2')
            ->endTime('end_time6')
            ->startDate('start_date2')
            ->endDate('end_date4')
            ->minKwh(49.54)
            ->build()
    )
    ->build();
```

