
# Tariff

A Tariff object consists of a list of one or more Tariff Elements, which in turn consist of
Price Components. A Tariff Element is a group of Price Components that apply under the same
conditions. The rules for the conditions under which a Tariff Element applies are known as
its "restrictions". A Price Component describes how the usage of a particular dimension
(time, energy, etcetera) is mapped to an amount of money owed.

When the list of Tariff Elements contains more than one Element that has a Price Component
for a certain dimension, then the first Tariff Element with a Price Component for that
dimension in the list with matching Tariff Restrictions will be used.

To define a "Free of Charge" tariff in OCPI, a Tariff containing one Tariff Element with
no restrictions containing one Price Component with type = FLAT and price = 0.00 has to
be provided.

## Structure

`Tariff`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Tariff.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getCountryCode(): string | setCountryCode(string countryCode): void |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Tariff (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getPartyId(): string | setPartyId(string partyId): void |
| `id` | `string` | Required | Uniquely identifies the tariff within the CPO's platform (and suboperator platforms).<br><br>**Constraints**: *Maximum Length*: `64` | getId(): string | setId(string id): void |
| `currency` | `string` | Required | ISO-4217 code of the currency of this tariff.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getCurrency(): string | setCurrency(string currency): void |
| `type` | [`?string(TariffTypeEnum)`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. | getType(): ?string | setType(?string type): void |
| `tariffAltText` | [`?(DisplayText[])`](../../doc/models/display-text.md) | Optional | List of multi-language alternative tariff info texts. | getTariffAltText(): ?array | setTariffAltText(?array tariffAltText): void |
| `tariffAltUrl` | `?string` | Optional | URL to a web page that contains an explanation of the tariff information in human readable form. | getTariffAltUrl(): ?string | setTariffAltUrl(?string tariffAltUrl): void |
| `minPrice` | [`?PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. | getMinPrice(): ?PriceLimit | setMinPrice(?PriceLimit minPrice): void |
| `maxPrice` | [`?PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. | getMaxPrice(): ?PriceLimit | setMaxPrice(?PriceLimit maxPrice): void |
| `preauthorizeAmount` | `?float` | Optional | The amount that a Payment Terminal Provider should preauthorize when handling card<br>payment for a Session with this Tariff. | getPreauthorizeAmount(): ?float | setPreauthorizeAmount(?float preauthorizeAmount): void |
| `taxIncluded` | [`string(TaxIncludedEnum)`](../../doc/models/tax-included-enum.md) | Required | Indicates whether tax is included in the tariff price components. | getTaxIncluded(): string | setTaxIncluded(string taxIncluded): void |
| `elements` | [`TariffElement[]`](../../doc/models/tariff-element.md) | Required | List of Tariff Elements.<br><br>**Constraints**: *Minimum Items*: `1` | getElements(): array | setElements(array elements): void |
| `startDateTime` | `?DateTime` | Optional | The time when this tariff becomes active, in UTC. time_zone field of the Location can<br>be used to convert to local time. Typically used for a new tariff that is already given<br>with the location, before it becomes active. | getStartDateTime(): ?\DateTime | setStartDateTime(?\DateTime startDateTime): void |
| `endDateTime` | `?DateTime` | Optional | The time after which this tariff is no longer valid, in UTC. time_zone field of the<br>Location can be used to convert to local time. Typically used when this tariff is going<br>to be replaced with a different tariff in the near future. | getEndDateTime(): ?\DateTime | setEndDateTime(?\DateTime endDateTime): void |
| `energyMix` | [`?EnergyMix`](../../doc/models/energy-mix.md) | Optional | This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff. | getEnergyMix(): ?EnergyMix | setEnergyMix(?EnergyMix energyMix): void |
| `lastUpdated` | `DateTime` | Required | Timestamp when this Tariff was last updated (or created). | getLastUpdated(): \DateTime | setLastUpdated(\DateTime lastUpdated): void |
| `shellServiceProductId` | `?string` | Optional | Unique identifier for the service, which has a one-to-one relationship with the corresponding product identifier (shell_service_product_ID).<br><br>**Constraints**: *Maximum Length*: `100` | getShellServiceProductId(): ?string | setShellServiceProductId(?string shellServiceProductId): void |
| `shellServiceProviderName` | `?string` | Optional | Name of the service provider, which has a one-to-one relationship with the corresponding product name (shell_service_provider_name).<br><br>**Constraints**: *Maximum Length*: `100` | getShellServiceProviderName(): ?string | setShellServiceProviderName(?string shellServiceProviderName): void |
| `shellServiceName` | `?string` | Optional | Name of the charging service, which has a one-to-one relationship with the corresponding product name (shell_service_name).<br><br>**Constraints**: *Maximum Length*: `100` | getShellServiceName(): ?string | setShellServiceName(?string shellServiceName): void |
| `legacyType` | [`?string(TariffTypeEnum)`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. | getLegacyType(): ?string | setLegacyType(?string legacyType): void |
| `addOnFee` | [`?(AddOnFee[])`](../../doc/models/add-on-fee.md) | Optional | - | getAddOnFee(): ?array | setAddOnFee(?array addOnFee): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TaxIncludedEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffElementBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceComponentBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\TariffTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceLimitBuilder;

$tariff = TariffBuilder::init(
    'country_code6',
    'party_id8',
    'id6',
    'currency6',
    TaxIncludedEnum::YES,
    [
        TariffElementBuilder::init(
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
            ->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->type(TariffTypeEnum::PROFILE_CHEAP)
    ->tariffAltText(
        [
            DisplayTextBuilder::init(
                'language6',
                'text4'
            )->build(),
            DisplayTextBuilder::init(
                'language6',
                'text4'
            )->build(),
            DisplayTextBuilder::init(
                'language6',
                'text4'
            )->build()
        ]
    )
    ->tariffAltUrl('tariff_alt_url2')
    ->minPrice(
        PriceLimitBuilder::init(
            101.04
        )
            ->afterTaxes(247.66)
            ->build()
    )
    ->maxPrice(
        PriceLimitBuilder::init(
            63.46
        )
            ->afterTaxes(210.08)
            ->build()
    )
    ->shellServiceProductId('ionna-premium')
    ->shellServiceProviderName('ChargingNetwork')
    ->shellServiceName('IONNA Premium')
    ->build();
```

