
# Geo Location

This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.
Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.
More is always better. Seven decimal places gives approximately 1cm precision.

## Structure

`GeoLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `latitude` | `string` | Required | Latitude of the point in decimal degree. Example 50.770774. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `-?[0-9]{1,2}\.[0-9]{5,7}` | getLatitude(): string | setLatitude(string latitude): void |
| `longitude` | `string` | Required | Longitude of the point in decimal degree. Example -126.104965. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `11`, *Pattern*: `-?[0-9]{1,3}\.[0-9]{5,7}` | getLongitude(): string | setLongitude(string longitude): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;

$geoLocation = GeoLocationBuilder::init(
    '50.770774',
    '-126.104965'
)->build();
```

