
# Account Details

## Structure

`AccountDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | Unique identifier for the account | getAccountId(): string | setAccountId(string accountId): void |
| `accountState` | [`string(AccountStateEnum)`](../../doc/models/account-state-enum.md) | Required | Current state of the account:<br><br>* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step<br>* ACTIVE: user creation fully finished, e.g. also payment method added<br>* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired) | getAccountState(): string | setAccountState(string accountState): void |
| `accountStateReason` | [`?string(AccountStateReasonEnum)`](../../doc/models/account-state-reason-enum.md) | Optional | Reason for the current account state:<br><br>* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904<br>* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900<br>* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903<br>* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906<br>* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907<br>* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908<br>* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910<br><br>The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING) | getAccountStateReason(): ?string | setAccountStateReason(?string accountStateReason): void |
| `products` | [`Product[]`](../../doc/models/product.md) | Required | - | getProducts(): array | setProducts(array products): void |
| `benefits` | [`?(Benefit[])`](../../doc/models/benefit.md) | Optional | - | getBenefits(): ?array | setBenefits(?array benefits): void |
| `emaids` | [`?(Emaid[])`](../../doc/models/emaid.md) | Optional | - | getEmaids(): ?array | setEmaids(?array emaids): void |
| `createdAt` | `DateTime` | Required | Timestamp when the account was created. | getCreatedAt(): \DateTime | setCreatedAt(\DateTime createdAt): void |
| `updatedAt` | `DateTime` | Required | Timestamp when the account was last updated. In initial account creation, same as created_at. | getUpdatedAt(): \DateTime | setUpdatedAt(\DateTime updatedAt): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AccountDetailsBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ProductBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\SubscriptionRenewalCadenceEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateReasonEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\BenefitBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EmaidBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TypeOfEmaidEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Status2Enum;

$accountDetails = AccountDetailsBuilder::init(
    'account_id8',
    AccountStateEnum::PENDING,
    [
        ProductBuilder::init(
            'ionna-premium',
            'IONNA Premium',
            'ChargingNetwork',
            DateTimeHelper::fromRfc3339DateTimeRequired('2026-01-01T00:00:00Z'),
            10
        )
            ->subscriptionValidUpto(DateTimeHelper::fromRfc3339DateTime('2026-12-31T00:00:00Z'))
            ->subscriptionNextPayment(DateTimeHelper::fromRfc3339DateTime('2026-12-31T00:00:00Z'))
            ->subscriptionFee(50)
            ->currency('USD')
            ->subscriptionRenewalCadence(SubscriptionRenewalCadenceEnum::NO_RENEWAL)
            ->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->accountStateReason(AccountStateReasonEnum::PAYMENT_METHOD_CARD_EXPIRED)
    ->benefits(
        [
            BenefitBuilder::init(
                'benefit_id6',
                'name4',
                128,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->currency('currency4')
                ->cposIncluded(
                    [
                        'cpos_included8',
                        'cpos_included9'
                    ]
                )
                ->cposExcluded(
                    [
                        'cpos_excluded2',
                        'cpos_excluded1',
                        'cpos_excluded0'
                    ]
                )
                ->initialValue(115.72)
                ->remainingValue(51.92)
                ->build(),
            BenefitBuilder::init(
                'benefit_id6',
                'name4',
                128,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->currency('currency4')
                ->cposIncluded(
                    [
                        'cpos_included8',
                        'cpos_included9'
                    ]
                )
                ->cposExcluded(
                    [
                        'cpos_excluded2',
                        'cpos_excluded1',
                        'cpos_excluded0'
                    ]
                )
                ->initialValue(115.72)
                ->remainingValue(51.92)
                ->build(),
            BenefitBuilder::init(
                'benefit_id6',
                'name4',
                128,
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->currency('currency4')
                ->cposIncluded(
                    [
                        'cpos_included8',
                        'cpos_included9'
                    ]
                )
                ->cposExcluded(
                    [
                        'cpos_excluded2',
                        'cpos_excluded1',
                        'cpos_excluded0'
                    ]
                )
                ->initialValue(115.72)
                ->remainingValue(51.92)
                ->build()
        ]
    )
    ->emaids(
        [
            EmaidBuilder::init(
                'emaid0',
                TypeOfEmaidEnum::APP,
                Status2Enum::ACTIVE
            )
                ->vin('vin4')
                ->pcid('pcid8')
                ->pkiContractStartDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->pkiContractEndDate(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                ->build()
        ]
    )
    ->build();
```

