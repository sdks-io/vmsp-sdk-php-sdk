
# Add on Fee

## Structure

`AddOnFee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | [`?string(ChargeTypeEnum)`](../../doc/models/charge-type-enum.md) | Optional | - | getName(): ?string | setName(?string name): void |
| `description` | `?string` | Optional | Description of the add-on fee | getDescription(): ?string | setDescription(?string description): void |
| `amount` | `?float` | Optional | Amount of the add-on fee | getAmount(): ?float | setAmount(?float amount): void |
| `feeCharged` | `?float` | Optional | Fee charged | getFeeCharged(): ?float | setFeeCharged(?float feeCharged): void |
| `type` | [`?string(AddOnFeeTypeEnum)`](../../doc/models/add-on-fee-type-enum.md) | Optional | - | getType(): ?string | setType(?string type): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AddOnFeeBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ChargeTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AddOnFeeTypeEnum;

$addOnFee = AddOnFeeBuilder::init()
    ->name(ChargeTypeEnum::RFID_FEE)
    ->description('description6')
    ->amount(79.98)
    ->feeCharged(136.92)
    ->type(AddOnFeeTypeEnum::HOURLY)
    ->build();
```

