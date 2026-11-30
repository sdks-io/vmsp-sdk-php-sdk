
# Benefit

## Structure

`Benefit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `benefitId` | `string` | Required | Unique identifier for the benefit. | getBenefitId(): string | setBenefitId(string benefitId): void |
| `benefitType` | `string` | Required, Constant | Type of benefit.<br><br>**Value**: `'WALLET'` | getBenefitType(): string | setBenefitType(string benefitType): void |
| `benefitUnit` | `string` | Required, Constant | Unit of the benefit.<br><br>**Value**: `'CREDIT'` | getBenefitUnit(): string | setBenefitUnit(string benefitUnit): void |
| `name` | `string` | Required | Name of the benefit. | getName(): string | setName(string name): void |
| `currency` | `?string` | Optional | Currency code, ISO4217. | getCurrency(): ?string | setCurrency(?string currency): void |
| `priority` | `int` | Required | Priority level of the benefit. | getPriority(): int | setPriority(int priority): void |
| `cposIncluded` | `?(string[])` | Optional | List of CPO IDs that are included for this benefit. If specified, only these CPOs are eligible. If not specified along with cpos_excluded, all CPOs are included. | getCposIncluded(): ?array | setCposIncluded(?array cposIncluded): void |
| `cposExcluded` | `?(string[])` | Optional | List of CPO IDs that are excluded from this benefit. If specified, all CPOs except these are eligible. | getCposExcluded(): ?array | setCposExcluded(?array cposExcluded): void |
| `initialValue` | `?float` | Optional | Initial credit value assigned to the benefit, if applicable. | getInitialValue(): ?float | setInitialValue(?float initialValue): void |
| `remainingValue` | `?float` | Optional | Remaining credit value associated with the benefit, reflecting what is left for the customer to use. | getRemainingValue(): ?float | setRemainingValue(?float remainingValue): void |
| `activatedOn` | `DateTime` | Required | Date when the benefit was activated for the customer in ISO 8601 format. | getActivatedOn(): \DateTime | setActivatedOn(\DateTime activatedOn): void |
| `expiresOn` | `DateTime` | Required | Expiration date of the benefit, indicating until when it remains valid in ISO 8601 format. | getExpiresOn(): \DateTime | setExpiresOn(\DateTime expiresOn): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\BenefitBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;

$benefit = BenefitBuilder::init(
    'ionna-wallet',
    'IONNA wallet',
    1,
    DateTimeHelper::fromRfc3339DateTimeRequired('2026-01-01T00:00:00Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2026-12-31T00:00:00Z')
)
    ->currency('USD')
    ->cposIncluded(
        [
            'ION'
        ]
    )
    ->cposExcluded(
        [
            'TSL'
        ]
    )
    ->initialValue(300)
    ->remainingValue(250)
    ->build();
```

