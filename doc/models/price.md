
# Price

Price information with tax details.

## Structure

`Price`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `beforeTaxes` | `float` | Required | Price/Cost excluding taxes. | getBeforeTaxes(): float | setBeforeTaxes(float beforeTaxes): void |
| `taxes` | [`?(TaxAmount[])`](../../doc/models/tax-amount.md) | Optional | All taxes that are applicable to this price and relevant to the receiver of the Session or CDR. | getTaxes(): ?array | setTaxes(?array taxes): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TaxAmountBuilder;

$price = PriceBuilder::init(
    183.82
)
    ->taxes(
        [
            TaxAmountBuilder::init(
                'name0',
                37.12
            )
                ->accountNumber('account_number0')
                ->percentage(98.08)
                ->build(),
            TaxAmountBuilder::init(
                'name0',
                37.12
            )
                ->accountNumber('account_number0')
                ->percentage(98.08)
                ->build()
        ]
    )
    ->build();
```

