
# CDR 1

Response data object or list of objects.

## Structure

`CDR1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this CDR.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getCountryCode(): string | setCountryCode(string countryCode): void |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this CDR (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getPartyId(): string | setPartyId(string partyId): void |
| `id` | `string` | Required | Uniquely identifies the CDR.<br><br>**Constraints**: *Maximum Length*: `64` | getId(): string | setId(string id): void |
| `startDateTime` | `DateTime` | Required | Start timestamp of the charging session, or in-case of a reservation (before the start of a session) the start of the reservation. | getStartDateTime(): \DateTime | setStartDateTime(\DateTime startDateTime): void |
| `endDateTime` | `DateTime` | Required | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. | getEndDateTime(): \DateTime | setEndDateTime(\DateTime endDateTime): void |
| `sessionId` | `?string` | Optional | Unique ID of the Session for which this CDR is sent. Is only allowed to be omitted when the CPO has not implemented the Sessions module or this CDR is the result of a reservation that never became a charging session.<br><br>**Constraints**: *Maximum Length*: `36` | getSessionId(): ?string | setSessionId(?string sessionId): void |
| `bookingId` | `?string` | Optional | Unique ID of the Booking for which this CDR can also be sent. Is only allowed to be omitted when the Session was reserved.<br><br>**Constraints**: *Maximum Length*: `36` | getBookingId(): ?string | setBookingId(?string bookingId): void |
| `cdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. | getCdrToken(): CdrToken | setCdrToken(CdrToken cdrToken): void |
| `authMethod` | [`string(AuthMethodEnum)`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. | getAuthMethod(): string | setAuthMethod(string authMethod): void |
| `authorizationReference` | `?string` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` | getAuthorizationReference(): ?string | setAuthorizationReference(?string authorizationReference): void |
| `cdrLocation` | [`CdrLocation`](../../doc/models/cdr-location.md) | Required | The CdrLocation class contains only the relevant information from the Location object<br>that is needed in a CDR. | getCdrLocation(): CdrLocation | setCdrLocation(CdrLocation cdrLocation): void |
| `meterId` | `?string` | Optional | Identification of the Meter inside the Charge Point.<br><br>**Constraints**: *Maximum Length*: `255` | getMeterId(): ?string | setMeterId(?string meterId): void |
| `currency` | `string` | Required | Currency of the CDR in ISO 4217 Code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getCurrency(): string | setCurrency(string currency): void |
| `tariffs` | [`?(Tariff[])`](../../doc/models/tariff.md) | Optional | List of relevant Tariffs, see the Tariffs module. When relevant, a "Free of Charge"<br>tariff should also be in this list, and point to a defined "Free of Charge" Tariff. | getTariffs(): ?array | setTariffs(?array tariffs): void |
| `chargingPeriods` | [`ChargingPeriod[]`](../../doc/models/charging-period.md) | Required | List of Charging Periods that make up this charging session.<br><br>**Constraints**: *Minimum Items*: `1` | getChargingPeriods(): array | setChargingPeriods(array chargingPeriods): void |
| `signedData` | [`?SignedData`](../../doc/models/signed-data.md) | Optional | This class contains all the information of the signed data. Which encoding method is used,<br>if needed, the public key and a list of signed values. | getSignedData(): ?SignedData | setSignedData(?SignedData signedData): void |
| `totalCost` | [`Price`](../../doc/models/price.md) | Required | Price information with tax details. | getTotalCost(): Price | setTotalCost(Price totalCost): void |
| `totalFixedCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalFixedCost(): ?Price | setTotalFixedCost(?Price totalFixedCost): void |
| `totalEnergy` | `float` | Required | Total energy charged, in kWh. | getTotalEnergy(): float | setTotalEnergy(float totalEnergy): void |
| `totalEnergyCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalEnergyCost(): ?Price | setTotalEnergyCost(?Price totalEnergyCost): void |
| `totalTime` | `float` | Required | Total duration of the charging session (including the duration of charging and not charging), in hours. | getTotalTime(): float | setTotalTime(float totalTime): void |
| `totalTimeCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalTimeCost(): ?Price | setTotalTimeCost(?Price totalTimeCost): void |
| `totalParkingTime` | `?float` | Optional | Total duration of the charging session where the EV was not charging (no energy was transferred between EVSE and EV), in hours. | getTotalParkingTime(): ?float | setTotalParkingTime(?float totalParkingTime): void |
| `totalParkingCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalParkingCost(): ?Price | setTotalParkingCost(?Price totalParkingCost): void |
| `totalReservationCost` | [`?Price`](../../doc/models/price.md) | Optional | Price information with tax details. | getTotalReservationCost(): ?Price | setTotalReservationCost(?Price totalReservationCost): void |
| `remark` | `?string` | Optional | Optional remark, can be used to provide additional human readable information to the CDR, for example reason why a transaction was stopped.<br><br>**Constraints**: *Maximum Length*: `255` | getRemark(): ?string | setRemark(?string remark): void |
| `addOnFee` | [`?(AddOnFee[])`](../../doc/models/add-on-fee.md) | Optional | - | getAddOnFee(): ?array | setAddOnFee(?array addOnFee): void |
| `invoiceReferenceId` | `?string` | Optional | This field can be used to reference an invoice, that will later be sent for this CDR. Making it easier to link a CDR to a given invoice. Maybe even group CDRs that will be on the same invoice.<br><br>**Constraints**: *Maximum Length*: `39` | getInvoiceReferenceId(): ?string | setInvoiceReferenceId(?string invoiceReferenceId): void |
| `credit` | `?bool` | Optional | When set to true, this is a Credit CDR, and the field credit_reference_id needs to be set as well. | getCredit(): ?bool | setCredit(?bool credit): void |
| `creditReferenceId` | `?string` | Optional | Is required to be set for a Credit CDR. This SHALL contain the id of the CDR for which this is a Credit CDR.<br><br>**Constraints**: *Maximum Length*: `39` | getCreditReferenceId(): ?string | setCreditReferenceId(?string creditReferenceId): void |
| `homeChargingCompensation` | `?bool` | Optional | When set to true, this CDR is for a charging session using the home charger of the EV Driver for which the energy cost needs to be financially compensated to the EV Driver. | getHomeChargingCompensation(): ?bool | setHomeChargingCompensation(?bool homeChargingCompensation): void |
| `lastUpdated` | `DateTime` | Required | Timestamp when this CDR was last updated (or created). | getLastUpdated(): \DateTime | setLastUpdated(\DateTime lastUpdated): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CDR1Builder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrTokenBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TokenTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\AuthMethodEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\ConnectorFormatEnum;
use EMobilityVMSPOCPIAPIsLib\Models\PowerTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ChargingPeriodBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrDimensionBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CdrDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TaxAmountBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TaxIncludedEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffElementBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceComponentBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffDimensionTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\TariffRestrictionsBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TariffTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PriceLimitBuilder;

$cDR1 = CDR1Builder::init(
    'country_code8',
    'party_id0',
    'id8',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    CdrTokenBuilder::init(
        'country_code8',
        'party_id4',
        TokenTypeEnum::OTHER,
        'contract_id0'
    )->build(),
    AuthMethodEnum::WHITELIST,
    CdrLocationBuilder::init(
        'id4',
        'address0',
        'city4',
        'country8',
        GeoLocationBuilder::init(
            '50.770774',
            '-126.104965'
        )->build(),
        'evse_uid2',
        'evse_id6',
        'connector_id0',
        ConnectorTypeEnum::DOMESTIC_E,
        ConnectorFormatEnum::SOCKET,
        PowerTypeEnum::AC_1_PHASE
    )
        ->name('name4')
        ->postalCode('postal_code6')
        ->state('state0')
        ->build(),
    'currency8',
    [
        ChargingPeriodBuilder::init(
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            [
                CdrDimensionBuilder::init(
                    CdrDimensionTypeEnum::MAX_POWER,
                    148.9
                )->build()
            ]
        )
            ->tariffId('tariff_id2')
            ->build()
    ],
    PriceBuilder::init(
        40.94
    )
        ->taxes(
            [
                TaxAmountBuilder::init(
                    'name0',
                    37.12
                )
                    ->accountNumber('account_number0')
                    ->percentage(98.08)
                    ->build()
            ]
        )
        ->build(),
    78.68,
    54.6,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->sessionId('session_id0')
    ->bookingId('booking_id2')
    ->authorizationReference('authorization_reference8')
    ->meterId('meter_id0')
    ->tariffs(
        [
            TariffBuilder::init(
                'country_code8',
                'party_id0',
                'id8',
                'currency8',
                TaxIncludedEnum::NO,
                [
                    TariffElementBuilder::init(
                        [
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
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
                ->type(TariffTypeEnum::PROFILE_FAST)
                ->tariffAltText(
                    [
                        DisplayTextBuilder::init(
                            'language6',
                            'text4'
                        )->build()
                    ]
                )
                ->tariffAltUrl('tariff_alt_url4')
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
                ->build(),
            TariffBuilder::init(
                'country_code8',
                'party_id0',
                'id8',
                'currency8',
                TaxIncludedEnum::NO,
                [
                    TariffElementBuilder::init(
                        [
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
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
                ->type(TariffTypeEnum::PROFILE_FAST)
                ->tariffAltText(
                    [
                        DisplayTextBuilder::init(
                            'language6',
                            'text4'
                        )->build()
                    ]
                )
                ->tariffAltUrl('tariff_alt_url4')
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
                ->build(),
            TariffBuilder::init(
                'country_code8',
                'party_id0',
                'id8',
                'currency8',
                TaxIncludedEnum::NO,
                [
                    TariffElementBuilder::init(
                        [
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
                            PriceComponentBuilder::init(
                                TariffDimensionTypeEnum::CONGESTION_TIME,
                                107.9,
                                52
                            )
                                ->vat(186.46)
                                ->build(),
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
                ->type(TariffTypeEnum::PROFILE_FAST)
                ->tariffAltText(
                    [
                        DisplayTextBuilder::init(
                            'language6',
                            'text4'
                        )->build()
                    ]
                )
                ->tariffAltUrl('tariff_alt_url4')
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
                ->build()
        ]
    )
    ->build();
```

