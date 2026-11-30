
# Account Response

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?AccountDetails2`](../../doc/models/account-details-2.md) | Optional | Response data object or list of objects. | getData(): ?AccountDetails2 | setData(?AccountDetails2 data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AccountResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AccountDetails2Builder;
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ProductBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\SubscriptionRenewalCadenceEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateReasonEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\BenefitBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EmaidBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TypeOfEmaidEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Status2Enum;

$accountResponse = AccountResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message4')
    ->data(
        AccountDetails2Builder::init(
            'account_id2',
            AccountStateEnum::PENDING,
            [
                ProductBuilder::init(
                    'service_product_id4',
                    'service_name8',
                    'service_provider_name0',
                    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
                    166.88
                )
                    ->subscriptionValidUpto(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->subscriptionNextPayment(DateTimeHelper::fromRfc3339DateTime('2016-03-13T12:52:32.123Z'))
                    ->subscriptionFee(35.3)
                    ->currency('currency8')
                    ->subscriptionRenewalCadence(SubscriptionRenewalCadenceEnum::QUARTERLY)
                    ->build()
            ],
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
        )
            ->accountStateReason(AccountStateReasonEnum::USER_PENDING_DELETION)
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
            ->build()
    )
    ->build();
```

