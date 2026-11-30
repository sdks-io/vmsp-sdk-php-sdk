# CD Rs PUSH

```php
$cDRsPUSHController = $client->getCDRsPUSHController();
```

## Class Name

`CDRsPUSHController`


# Receiver Post Cdr

Creates a new CDR. The POST method should contain the full and final CDR object.
CDRs cannot be changed or replaced once sent. Instead, a Credit CDR can be sent. Even though CDRs cannot change, it is possible that CDRs are delivered more than once.

```php
function receiverPostCdr(string $xRequestID, string $xCorrelationID, CDR $body): OCPIResponse
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`CDR`](../../doc/models/cdr.md) | Body, Required | The new CDR object. |

## Response Type

**201**: CDR successfully created. The Location header contains the URL to the newly created CDR.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$body = CDRBuilder::init(
    'country_code6',
    'party_id8',
    'id6',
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
    )->build(),
    'currency6',
    [
        ChargingPeriodBuilder::init(
            DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
            [
                CdrDimensionBuilder::init(
                    CdrDimensionTypeEnum::MAX_POWER,
                    148.9
                )->build()
            ]
        )->build()
    ],
    PriceBuilder::init(
        40.94
    )->build(),
    208.56,
    184.48,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();

$cDRsPUSHController = $client->getCDRsPUSHController();

try {
    $result = $cDRsPUSHController->receiverPostCdr(
        $xRequestID,
        $xCorrelationID,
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

