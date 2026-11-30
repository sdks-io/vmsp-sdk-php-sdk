
# Price Limit

Price limit with before and after taxes values.

## Structure

`PriceLimit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `beforeTaxes` | `float` | Required | Price/Cost excluding taxes. | getBeforeTaxes(): float | setBeforeTaxes(float beforeTaxes): void |
| `afterTaxes` | `?float` | Optional | Price/Cost including taxes. | getAfterTaxes(): ?float | setAfterTaxes(?float afterTaxes): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceLimitBuilder;

$priceLimit = PriceLimitBuilder::init(
    54.34
)
    ->afterTaxes(200.96)
    ->build();
```

