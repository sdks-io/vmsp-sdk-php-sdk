
# Tax Amount

Tax information for a price component.

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | A description of the tax. In countries where a tax name is required like Canada this can be something like "QST". In countries where this is not required, this can be something more generic like "VAT" or "General Sales Tax". | getName(): string | setName(string name): void |
| `accountNumber` | `?string` | Optional | Tax Account Number of the business entity remitting these taxes. Optional as this is not required in all countries. | getAccountNumber(): ?string | setAccountNumber(?string accountNumber): void |
| `percentage` | `?float` | Optional | Tax percentage. Optional as this is not required in all countries. | getPercentage(): ?float | setPercentage(?float percentage): void |
| `amount` | `float` | Required | The amount of money of this tax that is due. | getAmount(): float | setAmount(float amount): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TaxAmountBuilder;

$taxAmount = TaxAmountBuilder::init(
    'name8',
    60.3
)
    ->accountNumber('account_number8')
    ->percentage(121.26)
    ->build();
```

