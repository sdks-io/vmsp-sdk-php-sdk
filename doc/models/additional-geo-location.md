
# Additional Geo Location

This class defines an additional geo location that is relevant for the Charge Point. The geodetic system to be used is WGS 84.

## Structure

`AdditionalGeoLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `latitude` | `string` | Required | Latitude of the point in decimal degree. Example 50.770774. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `-?[0-9]{1,2}\.[0-9]{5,7}` | getLatitude(): string | setLatitude(string latitude): void |
| `longitude` | `string` | Required | Longitude of the point in decimal degree. Example -126.104965. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `11`, *Pattern*: `-?[0-9]{1,3}\.[0-9]{5,7}` | getLongitude(): string | setLongitude(string longitude): void |
| `name` | [`?DisplayText`](../../doc/models/display-text.md) | Optional | Multi-language text with a language code and text value. | getName(): ?DisplayText | setName(?DisplayText name): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\AdditionalGeoLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;

$additionalGeoLocation = AdditionalGeoLocationBuilder::init(
    'latitude6',
    'longitude6'
)
    ->name(
        DisplayTextBuilder::init(
            'language2',
            'text0'
        )->build()
    )->build();
```

