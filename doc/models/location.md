
# Location

The Location object describes the location and its properties where a group of EVSEs
that belong together are installed. Typically, the Location object is the exact location
of the group of EVSEs, but it can also be the entrance of a parking garage which contains
these EVSEs. The exact way to reach each EVSE can be further specified by its own properties.

## Structure

`Location`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chargingAccessibility` | `?string` | Optional | Site accessibility by vehicle or program. This field is specific for Tesla chargers. | getChargingAccessibility(): ?string | setChargingAccessibility(?string chargingAccessibility): void |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Location.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getCountryCode(): string | setCountryCode(string countryCode): void |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Location (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getPartyId(): string | setPartyId(string partyId): void |
| `id` | `string` | Required | Uniquely identifies the location within the CPOs platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` | getId(): string | setId(string id): void |
| `publish` | `bool` | Required | Defines if a Location may be published on a website or app etc.<br>When the same location has EVSEs that may be published and may not be published,<br>two 'Locations' should be created. | getPublish(): bool | setPublish(bool publish): void |
| `name` | `?string` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` | getName(): ?string | setName(?string name): void |
| `address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` | getAddress(): string | setAddress(string address): void |
| `city` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` | getCity(): string | setCity(string city): void |
| `postalCode` | `?string` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `state` | `?string` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` | getState(): ?string | setState(?string state): void |
| `province` | `?string` | Optional | Province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `100` | getProvince(): ?string | setProvince(?string province): void |
| `country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getCountry(): string | setCountry(string country): void |
| `coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. | getCoordinates(): GeoLocation | setCoordinates(GeoLocation coordinates): void |
| `relatedLocations` | [`?(AdditionalGeoLocation[])`](../../doc/models/additional-geo-location.md) | Optional | Geographical location of related points relevant to the user. | getRelatedLocations(): ?array | setRelatedLocations(?array relatedLocations): void |
| `parkingType` | [`?string(ParkingTypeEnum)`](../../doc/models/parking-type-enum.md) | Optional | Reflects the general type of the charge point's location. May be used for user information. | getParkingType(): ?string | setParkingType(?string parkingType): void |
| `evses` | [`?(EVSE[])`](../../doc/models/evse.md) | Optional | List of EVSEs that belong to this Location. | getEvses(): ?array | setEvses(?array evses): void |
| `helpPhone` | `?string` | Optional | Phone number for help or support at the location. New in OCPI 2.3.0.<br><br>**Constraints**: *Maximum Length*: `25` | getHelpPhone(): ?string | setHelpPhone(?string helpPhone): void |
| `directions` | [`?(DisplayText[])`](../../doc/models/display-text.md) | Optional | Human-readable directions on how to reach the location. | getDirections(): ?array | setDirections(?array directions): void |
| `operator` | [`?BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | getOperator(): ?BusinessDetails | setOperator(?BusinessDetails operator): void |
| `suboperator` | [`?BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | getSuboperator(): ?BusinessDetails | setSuboperator(?BusinessDetails suboperator): void |
| `owner` | [`?BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | getOwner(): ?BusinessDetails | setOwner(?BusinessDetails owner): void |
| `facilities` | [`?(string(FacilityEnum)[])`](../../doc/models/facility-enum.md) | Optional | Optional list of facilities this charging location directly belongs to. | getFacilities(): ?array | setFacilities(?array facilities): void |
| `timeZone` | `string` | Required | One of IANA tzdata's TZ-values representing the time zone of the location. Examples "Europe/Oslo", "Europe/Zurich".<br><br>**Constraints**: *Maximum Length*: `255` | getTimeZone(): string | setTimeZone(string timeZone): void |
| `openingTimes` | [`?Hours`](../../doc/models/hours.md) | Optional | Opening and access hours of the location. | getOpeningTimes(): ?Hours | setOpeningTimes(?Hours openingTimes): void |
| `chargingWhenClosed` | `?bool` | Optional | Indicates if the EVSEs are still charging outside the opening hours of the location. Default is true. | getChargingWhenClosed(): ?bool | setChargingWhenClosed(?bool chargingWhenClosed): void |
| `images` | [`?(Image[])`](../../doc/models/image.md) | Optional | Links to images related to the location such as photos or logos. | getImages(): ?array | setImages(?array images): void |
| `lastUpdated` | `DateTime` | Required | Timestamp when this Location or one of its EVSEs or Connectors were last updated (or created). | getLastUpdated(): \DateTime | setLastUpdated(\DateTime lastUpdated): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\LocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\GeoLocationBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;

$location = LocationBuilder::init(
    'country_code4',
    'party_id6',
    'id4',
    false,
    'address0',
    'city6',
    'country8',
    GeoLocationBuilder::init(
        '50.770774',
        '-126.104965'
    )->build(),
    'time_zone6',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->chargingAccessibility('charging_accessibility4')
    ->name('name4')
    ->postalCode('postal_code6')
    ->state('state0')
    ->province('province2')
    ->build();
```

