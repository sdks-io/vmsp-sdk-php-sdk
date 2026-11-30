# Locations PUSH

```php
$locationsPUSHController = $client->getLocationsPUSHController();
```

## Class Name

`LocationsPUSHController`


# Receiver Put Location

The CPO pushes available Location objects to the eMSP.
PUT can be used to send new Location objects to the eMSP but also to replace existing Locations.

The country_code and party_id in the URL SHALL be the same value as the country_code and
party_id in the Location object being pushed.

```php
function receiverPutLocation(
    string $xRequestID,
    string $xCorrelationID,
    string $countryCode,
    string $partyId,
    string $locationId,
    Location $body
): OCPIResponse
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `countryCode` | `string` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `locationId` | `string` | Template, Required | Location.id of the Location object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Location`](../../doc/models/location.md) | Body, Required | New Location object, or Location object to replace. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$countryCode = 'country_code0';

$partyId = 'party_id2';

$locationId = 'location_id4';

$body = LocationBuilder::init(
    'country_code6',
    'party_id8',
    'id6',
    false,
    'address2',
    'city4',
    'country0',
    GeoLocationBuilder::init(
        '50.770774',
        '-126.104965'
    )->build(),
    'time_zone8',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();

$locationsPUSHController = $client->getLocationsPUSHController();

try {
    $result = $locationsPUSHController->receiverPutLocation(
        $xRequestID,
        $xCorrelationID,
        $countryCode,
        $partyId,
        $locationId,
        $body
    );
    echo 'OCPIResponse:';
    var_dump($result);
} catch (OCPIErrorResponseException $exp) {
    echo 'Caught OCPIErrorResponseException:', $exp;
} catch (OCPIUnauthorizedResponseException $exp) {
    echo 'Caught OCPIUnauthorizedResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

