
# V3 Locations Response

## Structure

`V3LocationsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?(Location[])`](../../doc/models/location.md) | Optional | Response data object or list of objects. | getData(): ?array | setData(?array data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\V3LocationsResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\LocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;

$v3LocationsResponse = V3LocationsResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message2')
    ->data(
        [
            LocationBuilder::init(
                'country_code0',
                'party_id2',
                'id0',
                false,
                'address6',
                'city0',
                'country4',
                GeoLocationBuilder::init(
                    'latitude4',
                    'longitude4'
                )->build(),
                'time_zone2',
                DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
            )
                ->chargingAccessibility('charging_accessibility0')
                ->name('name0')
                ->postalCode('postal_code2')
                ->state('state6')
                ->province('province4')
                ->build()
        ]
    )
    ->build();
```

