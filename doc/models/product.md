
# Product

List of subscription products associated with the user account.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `serviceProductId` | `string` | Required | Unique identifier for the service product. | getServiceProductId(): string | setServiceProductId(string serviceProductId): void |
| `serviceName` | `string` | Required | Name of the service. | getServiceName(): string | setServiceName(string serviceName): void |
| `serviceProviderName` | `string` | Required | Name of the service provider. | getServiceProviderName(): string | setServiceProviderName(string serviceProviderName): void |
| `subscribedOn` | `DateTime` | Required | Timestamp when the service was subscribed to. | getSubscribedOn(): \DateTime | setSubscribedOn(\DateTime subscribedOn): void |
| `subscriptionValidUpto` | `?DateTime` | Optional | Date until which the subscription is valid. | getSubscriptionValidUpto(): ?\DateTime | setSubscriptionValidUpto(?\DateTime subscriptionValidUpto): void |
| `subscriptionNextPayment` | `?DateTime` | Optional | Date of the next payment. | getSubscriptionNextPayment(): ?\DateTime | setSubscriptionNextPayment(?\DateTime subscriptionNextPayment): void |
| `subscriptionFee` | `?float` | Optional | Subscription fee amount. | getSubscriptionFee(): ?float | setSubscriptionFee(?float subscriptionFee): void |
| `currency` | `?string` | Optional | Currency code (ISO 4217). | getCurrency(): ?string | setCurrency(?string currency): void |
| `subscriptionRenewalCadence` | [`?string(SubscriptionRenewalCadenceEnum)`](../../doc/models/subscription-renewal-cadence-enum.md) | Optional | Subscription renewal frequency. | getSubscriptionRenewalCadence(): ?string | setSubscriptionRenewalCadence(?string subscriptionRenewalCadence): void |
| `discount` | `float` | Required | Discount value associated with the product. | getDiscount(): float | setDiscount(float discount): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ProductBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\SubscriptionRenewalCadenceEnum;

$product = ProductBuilder::init(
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
    ->build();
```

